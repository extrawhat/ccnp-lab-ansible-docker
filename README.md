\# CCNP Lab - Docker + Ansible + GNS3 整合環境



這是一個用來準備 CCNP 考試的 Docker 容器模擬網路環境，使用 Ansible 自動建立拓撲，並可整合到 GNS3 使用。



\## 📦 功能



\- 使用 Ansible 一鍵部署 Docker 拓撲

\- 使用 FRRouting 模擬路由器 (支援 OSPF、BGP)

\- 可整合 GNS3 GUI 進行拓撲視覺化與封包觀察

\- 自動配置 FRR 設定檔（Jinja2 模板）



\## 🚀 快速開始



```bash

\# 安裝 Ansible 所需套件

ansible-galaxy collection install community.docker



\# 啟動實驗環境

ansible-playbook playbook.yml



