# IDM Activation Script

## 🚀 Overview

The **IDM Activation Script** is a tool designed to activate **Internet Download Manager (IDM)** using multiple methods.
It provides options to:

* Activate IDM
* Reset the trial period
* Fix activation-related issues
* Freeze the trial notification screen

The script is designed to be **simple, reliable, and compatible with modern Windows versions**.

---

# 📜 Features

### 🔑 IDM Activation

* Activates IDM using the **registry lock method**
* Requires **Internet connection during activation**
* Allows **seamless IDM updates without reactivation**
* If activation is lost after an update, simply **reapply activation**

### 🔄 Reset IDM Trial

* Reset the **30-day trial period anytime**
* Fix **fake serial key popups**
* Restore IDM functionality if activation issues occur

---

# 💻 OS Requirements

Compatible with:

* Windows 7
* Windows 8
* Windows 8.1
* Windows 10
* Windows 11

---

# 🛠️ How to Use

## 1️⃣ Install IDM

Download and install **Internet Download Manager** before running the script.

---

## 2️⃣ Run CMD as Administrator

1. Open **Start Menu**
2. Search for **Command Prompt**
3. Right-click and select **Run as Administrator**

---

## 3️⃣ Choose an Option

Run the script and select one of the following options:

* **[1] Activate IDM**
* **[2] Freeze Trial Nag Screen**

---

## 4️⃣ Force Activation (If Needed)

If you selected **[1] Activate**, press:

```
9
```

This will start the **force activation process**.

---

## 5️⃣ Freeze Trial Mode

If you selected **[2] Freeze Trial**, the script will:

* Freeze the trial notification screen
* Download several **test files**
* Verify that **IDM is functioning properly**

---

## 6️⃣ Done!

🎉 **Activation / Trial Freeze completed successfully.**

---

# ⚙️ Advanced Usage

You can run the script with parameters for automation.

| Parameter | Description                  |
| --------- | ---------------------------- |
| `/act`    | Run activation automatically |
| `/res`    | Reset IDM activation         |
| `/s`      | Silent mode                  |

Example:

```powershell
script.cmd /act
```

---

# 🛠️ Troubleshooting

If the script does not work properly:

1. **Uninstall IDM** from Control Panel
2. Remove any **previous activators**
3. Download and install the **latest IDM version**
4. Temporarily disable:

   * Windows Firewall
   * Antivirus real-time protection
5. Run the script again as **Administrator**

---

# 🪲 Changelog

| Version | Date       | Changes                                                                           |
| ------- | ---------- | --------------------------------------------------------------------------------- |
| v2.4    | 2024-09-10 | Improved activation process, added error handling, updated support for latest IDM |
| v2.3    | 2024-08-20 | Fixed fake serial popups with IDM 6.42b3, improved Freeze Trial                   |
| v2.2    | 2024-07-15 | Enhanced PowerShell security and reliability, added logging                       |
| v2.1    | 2024-06-30 | Fixed bugs in trial reset, improved error messages                                |
| v2.0    | 2024-06-01 | Major update: revamped activation and reset mechanisms                            |
| v1.2    | 2024-05-15 | Reintroduced activation with randomized registration details                      |
| v1.1    | 2024-04-20 | Replaced activation with Freeze Trial due to fake serial issues                   |
| v1.0    | 2024-03-15 | Added conhost relaunch and SID detection fixes                                    |
| v0.9    | 2024-02-20 | Improved registry scanning and activation detection                               |
| v0.8    | 2024-01-15 | Project moved to GitHub                                                           |

---

# 👥 Contributors

| Contributor       | Role                                                      |
| ----------------- | --------------------------------------------------------- |
| **Dukun Cabul**   | Original researcher of IDM trial reset & activation logic |
| **ShihabSkytar**  | Trial service port execution and bug fixes                |
| **WindowsAddict** | Ported AutoIt tool to batch script                        |
| **AveYo (@BAU)**  | Registry ownership & permission snippet                   |
| **abbodi1406**    | Batch scripting improvements                              |
| **dbenham**       | Console buffer height fix                                 |
| **BlankedWave**   | Change the URL to troll                                   |

---

# 🌐 Additional Resources

* **Website:** [https://www.blankedwave.github.io/](https://www.blankedwave.github.io)
* **Documentation:** [[Wiki Home](GitHub Wiki)](https://github.com/BlankedWave/IDM-Activation-Script/wiki)
* **Repository:** [[GitHub Repository](https://github.com/BlankedWave)](https://github.com/BlankedWave)

---

# 📞 Contact

If you need help or have questions, feel free to reach out:

📧 **Email:** [[aqil2401@gmail.com](mailto:aqil2401@gmail.com)](mailto:aqil2401@gmail.com)
🌐 **Website:** [https://www.blankedwave.github.io/](https://www.blankedwave.github.io)

---

*This project is maintained by the **IDM Activation Script Team**. For updates and more information, visit the [[GitHub Repository](https://github.com/BlankedWave/IDM-Activation-Script/)](https://github.com/BlankedWave/IDM-Activation-Script/).*
