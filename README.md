# azure-virtual-desktop-project
Real-world AVD ( Azure Virtual Desktop ) setup for isolated developer desktops with their own VM, persistent state and admin rights.
# Azure Virtual Desktop: Scenario 1 – Personal Desktops for Developers

## 🎯 Project Overview
This project deploys Azure Virtual Desktop in Personal Host Pool mode, where each user gets their own dedicated Windows 10 VM. Ideal for secure developer environments.

## 🏗️ Architecture Summary
- **Host Pool Type**: Personal
- **Assignment**: Automatic
- **Region**: Central India
- **VM Count**: 4 (Standard D2as v5)
- **Domain Join**: Microsoft Entra ID
- **Network**: Dedicated VNet (`avd_vnet`)
- **Security**:
  - No public inbound ports
  - Public IP removed post-deploy
  - Secure Boot and vTPM supported

## 📸 Screenshots
- Azure Portal view of Host Pool and Session Hosts
- Web Client showing AVD session

## 🔐 Access & Authentication
- User assignment via App Group
- Access via [AVD Web Client](https://rdweb.wvd.microsoft.com/arm/webclient)

## 💰 Cost Management
- VM size: `Standard D2as v5` (balanced cost-performance)
- Public IPs removed to avoid extra charges

## 📦 Tags Used
| Key         | Value      |
|-------------|------------|
| `project`   | `avd`      |
| `owner`     | `tausif`   |
| `environment` | `learning` |
| `avd`       | `avd_vnet` |

## 👨‍💻 Created By
Tausif — Cloud Security Learner
[Twitter: @syed__tausif](https://x.com/syed__tausif)
