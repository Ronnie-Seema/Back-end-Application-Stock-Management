# PhoneShop Admin Panel
#A NetBeans Java Swing Application
#Autor: RONNIE SEEMA
---

#Project Structure

```
PhoneShopAdmin/
├── src/
│   └── phoneshopadmin/
│       ├── Main.java                   ← Entry point (run this)
│       ├── model/
│       │   ├── Phone.java              ← Phone data model
│       │   └── Earphone.java           ← Earphone data model
│       ├── db/
│       │   └── DataManager.java        ← File-based persistence (no DB needed)
│       └── ui/
│           ├── Theme.java              ← Colour palette & fonts
│           ├── RoundedButton.java      ← Custom gradient button
│           ├── StyledTextField.java    ← Dark themed text input
│           ├── ImageDropPanel.java     ← Drag-and-drop image picker
│           ├── DashboardPanel.java     ← Home/stats screen
│           ├── PhonePanel.java         ← Phone CRUD screen
│           ├── EarphonePanel.java      ← Earphone CRUD screen
│           └── MainFrame.java          ← Main window with sidebar nav
├── nbproject/
│   ├── project.xml
│   └── project.properties
├── build.xml
├── manifest.mf
└── README.md
```

---

# How to Open in NetBeans

1. Open **NetBeans IDE** (17+ recommended)
2. Go to **File → Open Project**
3. Browse to the `PhoneShopAdmin` folder and click **Open Project**
4. Right-click the project → **Run** (or press F6)

#No external libraries needed.** The app uses only the Java SE standard library.

---

