# ProjetoK8s-Jupyter

Deploy de Jupyter Notebook em cluster Kubernetes.

## Autor

**Jonathan Souza**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/jonathan-souza-dos-santos-261623243)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JHONBIG/ProjetoK8s-Jupyter)

## Arquitetura

- **Namespace**: jupyter
- **Deployment**: jupyter-deployment (1 réplica)
- **Service**: NodePort (porta 30662)
- **Imagem**: jupyter/minimal-notebook:python-3.10

## Pré-requisitos

- Kubernetes cluster (K3s/minikube/EKS)
- kubectl configurado
- Security Group liberado para porta NodePort (30000-32767)

## Deploy

```bash
# 1. Criar namespace
kubectl apply -f jupyter-ns.yml

# 2. Criar deployment
kubectl apply -f jupyter-dp.yml

# 3. Criar serviço
kubectl expose deployment jupyter-deployment -n jupyter --type=NodePort --name=jupyter-svc

# 4. Verificar porta NodePort
kubectl get svc jupyter-svc -n jupyter
```

## Acessar Aplicação

```bash
# Obter porta NodePort
kubectl get svc jupyter-svc -n jupyter

# Acessar via navegador
http://<IP-PUBLICO>:<NODEPORT>
```

## Comandos Úteis

```bash
# Verificar pods
kubectl get pods -n jupyter

# Logs do pod
kubectl logs <pod-name> -n jupyter

# Atualizar imagem
kubectl set image deployment/jupyter-deployment jupyter-container=jupyter/minimal-notebook:python-3.10 -n jupyter

# Escalar réplicas
kubectl scale deployment jupyter-deployment --replicas=3 -n jupyter

# Deletar recursos
kubectl delete -f jupyter-dp.yml
kubectl delete svc jupyter-svc -n jupyter
```

## Troubleshooting

- **Não consegue acessar**: Verifique Security Group da EC2 (liberar porta NodePort)
- **Pod não inicia**: `kubectl describe pod <pod-name> -n jupyter`
- **Serviço não responde**: Verificar se labels do deployment correspondem ao selector do service
