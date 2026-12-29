Set argocd cluster as current context
aws eks --region us-east-1 update-kubeconfig --name argocd
See the current context
kubectl config current-context
Add cluster to ArgoCD
argocd cluster add arn:aws:eks:us-east-1:553486498609:cluster/argocd
