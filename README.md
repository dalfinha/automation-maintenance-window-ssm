# automation-maintenance-window-ssm
[DEMO] Criando um Automation do SSM para ser executado com Janelas de Manutenção distintas
---
# 📄 Automação SSM via Terraform com Janela de Manutenção

## 🔧 Objetivo
Criar uma automação usando AWS SSM, executada por uma **Maintenance Window** em uma **instância EC2**, usando **Terraform**.

---

## ✅ Recursos a serem criados

### 1. EC2 Instance
- AMI com SSM Agent (ex: Amazon Linux 2)
- Tags para targeting (ex: `Maintenance=enabled`)
- Role com permissões SSM

### 2. IAM Roles e Policies
- **Role da EC2**:
  - `AmazonSSMManagedInstanceCore`
- **Role de automação** (se usar documento do tipo `Automation`)

### 3. SSM Document
- Tipo: `Command` ou `Automation`
- Exemplo de step:
  ```json
  {
    "schemaVersion": "2.2",
    "description": "Exemplo de script",
    "mainSteps": [
      {
        "action": "aws:runShellScript",
        "name": "runScript",
        "inputs": {
          "runCommand": [
            "echo 'Executando automação...'",
            "uptime"
          ]
        }
      }
    ]
  }
  ```
- Criado via `aws_ssm_document` no Terraform

### 4. Maintenance Window
- Criar via `aws_ssm_maintenance_window`
- Parâmetros:
    - `schedule` (cron/rate)
    - `duration`
    - `cutoff`
    - `allow_unassociated_targets`

### 5. Maintenance Window Target
- Usar `aws_ssm_maintenance_window_target`
- Exemplo:
  ```hcl
  targets {
    key    = "tag:Maintenance"
    values = ["enabled"]
  }
  ```

### 6. Maintenance Window Task
- Criar via `aws_ssm_maintenance_window_task`
- Parâmetros:
    - `task_type = "RUN_COMMAND"`
    - Referência ao documento SSM
    - Definição dos `TaskInvocationParameters`
    - Concurrency e error control (`max_concurrency`, `max_errors`)

---