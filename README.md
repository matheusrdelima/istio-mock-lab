# 🧪 Istio Mock Lab (KIND + WireMock)

Este projeto demonstra como criar um ambiente local com:

* Kubernetes usando **KIND**
* Istio como **Service Mesh**
* WireMock para **simulação de APIs**
* Mock de **entrada** (cliente → API)
* Mock de **saída** (API → serviços externos)
* Chaveamento dinâmico via **headers**

---

# 📐 Arquitetura

```
                +----------------------+
                |      Cliente         |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |   Istio Gateway      |
                +----------+-----------+
                           |
        +------------------+------------------+
        |                                     |
        v                                     v
+----------------------+           +----------------------+
| WireMock (entrada)   |           |      App Real        |
| x-mock=true          |           |                      |
+----------------------+           +----------+-----------+
                                              |
                                              v
                                  +----------------------+
                                  | API Externa          |
                                  +----------+-----------+
                                             |
                                   (x-mock-out=true)
                                             |
                                             v
                                  +----------------------+
                                  | WireMock (saída)     |
                                  +----------------------+
```

---

# 🚀 Pré-requisitos

* Docker
* kubectl
* kind
* istioctl

---

# ⚙️ Setup do ambiente

## 1. Criar cluster

```bash
kind create cluster --name mock-lab
```

---

## 2. Instalar Istio

```bash
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

istioctl install --set profile=demo -y
kubectl label namespace default istio-injection=enabled
```

---

# 📦 Deploy dos componentes

## 3. Aplicação

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      containers:
        - name: app
          image: nginx
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: app
```

```bash
kubectl apply -f app.yaml
```

---

## 4. WireMock

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: wiremock-mappings
data:
  entrada.json: |
    {
      "request": { "method": "GET", "url": "/" },
      "response": {
        "status": 200,
        "jsonBody": { "message": "MOCK ENTRADA" }
      }
    }

  externo.json: |
    {
      "request": { "method": "GET", "url": "/payments" },
      "response": {
        "status": 200,
        "jsonBody": { "status": "MOCK EXTERNO" }
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wiremock
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wiremock
  template:
    metadata:
      labels:
        app: wiremock
    spec:
      containers:
        - name: wiremock
          image: wiremock/wiremock
          ports:
            - containerPort: 8080
          volumeMounts:
            - name: mappings
              mountPath: /home/wiremock/mappings
      volumes:
        - name: mappings
          configMap:
            name: wiremock-mappings
---
apiVersion: v1
kind: Service
metadata:
  name: wiremock
spec:
  ports:
    - port: 80
      targetPort: 8080
  selector:
    app: wiremock
```

```bash
kubectl apply -f wiremock.yaml
```

---

# 🌐 Configuração do Istio

## 5. Gateway

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: gateway
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        protocol: HTTP
        name: http
      hosts:
        - "*"
```

---

## 6. Mock de entrada

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: entrada
spec:
  hosts:
    - "*"
  gateways:
    - gateway
  http:
    - match:
        - headers:
            x-mock:
              exact: "true"
      route:
        - destination:
            host: wiremock
            port:
              number: 80

    - route:
        - destination:
            host: app
            port:
              number: 80
```

---

## 7. Mock de saída

```yaml
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external
spec:
  hosts:
    - api.externa.com
  ports:
    - number: 80
      protocol: HTTP
      name: http
  resolution: DNS
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: external-routing
spec:
  hosts:
    - api.externa.com
  http:
    - match:
        - headers:
            x-mock-out:
              exact: "true"
      route:
        - destination:
            host: wiremock
            port:
              number: 80

    - route:
        - destination:
            host: api.externa.com
```

---

## Aplicar configurações

```bash
kubectl apply -f gateway.yaml
kubectl apply -f entrada.yaml
kubectl apply -f external.yaml
```

---

# 🧪 Testes

## Port-forward do gateway

```bash
kubectl port-forward svc/istio-ingressgateway -n istio-system 8080:80
```

---

## 🔹 1. Requisição normal

```bash
curl localhost:8080
```

➡️ Esperado: HTML do nginx

---

## 🔹 2. Mock de entrada

```bash
curl -H "x-mock: true" localhost:8080
```

➡️ Resposta:

```json
{ "message": "MOCK ENTRADA" }
```

---

## 🔹 3. Mock de saída

Entrar no pod:

```bash
kubectl exec -it deploy/app -- sh
```

Chamada com mock:

```bash
curl -H "x-mock-out: true" http://api.externa.com/payments
```

➡️ Resposta:

```json
{ "status": "MOCK EXTERNO" }
```

---

# 🎯 Como funciona o chaveamento

| Tipo    | Header             | Efeito                    |
| ------- | ------------------ | ------------------------- |
| Entrada | `x-mock: true`     | Redireciona para WireMock |
| Saída   | `x-mock-out: true` | Mocka API externa         |

---

# 🧠 Observações importantes

* O **Istio faz o roteamento**, não a aplicação
* O **WireMock responde os mocks**
* Os **headers controlam o comportamento**
* A aplicação **não precisa ser alterada**
* Ideal para testes de:

  * Resiliência
  * Testes de contrato
  * Chaos Engineering
