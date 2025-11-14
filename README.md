# Instruction

- Create AKS
- Repo ref: https://github.com/thaitype/kubricate-demo

## How to run

1. `cd kubricate`
2. `bun install`
3. `bunx kubricate generate --stdout | kubectl apply -f -` apply to create AKS cluster
4. `kubectl get services --namespace demo-azure-global` get the external IP of the service
5. Open the external IP in your browser, `http://1.2.3.4:8080/`