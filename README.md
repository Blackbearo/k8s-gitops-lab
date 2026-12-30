# EKS GitOps

以 ArgoCD 與 Helm 將應用程式自動同步至 EKS，並由 AWS Load Balancer Controller 依 Ingress 建立 ALB 對外提供服務。

EKS 叢集由 [aws-modules-lab](https://github.com/Blackbearo/aws-modules-lab) 的 `terraform/environments/eks` 建立。

> 個人學習專案。叢集為控制費用，驗證後即銷毀，平時不在線上。

## 架構

```mermaid
flowchart LR
  D[修改 values / chart] -->|git push| G[(GitHub main)]
  subgraph EKS
    A[ArgoCD] -->|套用 chart| H[hello<br>Deployment / Service]
    A -->|ingress.enabled=true| I[Ingress]
    L[AWS Load Balancer<br>Controller] -->|監看| I
  end
  G -->|自動同步| A
  L -->|建立| B[ALB]
  U((使用者)) -->|HTTP 80| B
  B -->|target-type ip| H
```

## 成果

推送 `values.yaml` 後，ArgoCD 自動同步，經 ALB 網址看到更新後的內容（2026-12-01）：

![經 ALB 存取的網頁](docs/alb-result.png)

## 重點設計

| 項目 | 作法 |
|------|------|
| Git 為唯一來源 | `selfHeal` 還原手動修改，`prune` 清除 Git 已刪除的資源 |
| 改內容自動更新 Pod | Deployment 帶 `checksum/html`，ConfigMap 內容變更會觸發滾動更新 |
| ALB 直連 Pod | `target-type: ip`，不經 NodePort |
| Controller 權限 | 以 EKS Pod Identity 授權給指定 ServiceAccount，不使用 node role |
| 健康檢查 | readiness 檢查 HTTP，未通過不接流量；liveness 只檢查 port |
| 容器權限 | 移除全部 capabilities 後只加回 nginx 必要的 4 項，不掛載 ServiceAccount token |

## 目錄

| 路徑 | 內容 |
|------|------|
| `apps/` | ArgoCD Application |
| `charts/hello/` | Helm chart |
| `.github/workflows/` | 以臨時 kind 叢集部署 chart 並確認網頁內容 |

## 部署

```bash
aws eks update-kubeconfig --region ap-northeast-1 --name lab-eks                                    # 取得叢集連線設定
helm repo add argo https://argoproj.github.io/argo-helm                                            # 加入 ArgoCD chart 來源
helm install argocd argo/argo-cd --version 10.19.1 -n argocd --create-namespace                    # 安裝 ArgoCD
kubectl apply -f apps/hello.yaml                                                                   # 建立 Application，之後由 Git 控制
kubectl get applications -n argocd                                                                 # 預期 Synced / Healthy
```

## 對外開放（ALB）

```bash
helm repo add eks https://aws.github.io/eks-charts                                                 # 加入 LB Controller chart 來源
helm install aws-load-balancer-controller eks/aws-load-balancer-controller --version 3.6.3 \
  -n kube-system \
  --set clusterName=lab-eks \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-northeast-1 \
  --set vpcId=<VPC ID>                                                                             # ServiceAccount 名稱須與 Pod Identity association 一致
kubectl get ingress -n hello -w                                                                    # values 的 ingress.enabled 改 true 並 push 後，等待 ALB DNS 出現
```

## 銷毀順序

1. `ingress.enabled` 改為 `false` 並 push，由 ArgoCD 移除 Ingress
2. 確認 ALB 已刪除
3. `terraform destroy` 刪除叢集

> ⚠️ 不可用 `kubectl delete ingress`，`selfHeal` 會建回來；ALB 刪除前不可先移除 LB Controller，否則 ALB 與 Security Group 會殘留並擋住 VPC 刪除

## 本機驗證

```bash
helm lint charts/hello --strict                                    # 檢查 chart
helm template hello charts/hello --set ingress.enabled=true        # 檢視產生的 manifest
```
