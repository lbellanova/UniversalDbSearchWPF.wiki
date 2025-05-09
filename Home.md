Welcome to the UniversalDbSearchWPF wiki!
# 🚀 UniversalDbSearchWPF – Version 1.0

Dies ist die erste veröffentlichte Version des **Universal DB Search Tools**.  
Mit dieser Anwendung kannst du SQL Server-Datenbanken nach Texten und Zahlenwerten durchsuchen – inklusive CSV-Export und dynamischer Verbindungskonfiguration.

---

## 🧩 **Funktionen**

- 🔍 Suche nach Text- und Zahlenwerten in beliebigen Tabellen und Spalten
- 🎯 Filterung nach Tabellennamen (`LIKE`-Pattern)
- ✅ Nur Textspalten oder alle Spalten durchsuchbar
- 🧱 Primary Key-Werte in der Ergebnisliste verfügbar
- 📄 Ergebnisse als CSV exportierbar
- 🔐 Verbindungsparameter (Server, DB, Login, Passwort) direkt in der Oberfläche einstellbar

---

## 📥 **Installation und Nutzung**

1. Die ZIP-Datei herunterladen und entpacken.
2. Die Anwendung direkt über `UniversalDbSearchWPF.exe` starten.
3. Es ist **keine separate .NET-Installation** erforderlich (self-contained Build).

---

## 📚 **Verwendung**

### **Suchparameter:**
- **Suchbegriff**: Der Wert, nach dem gesucht werden soll.
- **Tabellenname LIKE**: Filter für Tabellennamen (z.B. `PERS%`).
- **Nur Textspalten**: Nur `varchar`/`nvarchar` durchsuchen.
- **Max. Tabellen**: Begrenzung der Anzahl der zu durchsuchenden Tabellen.

---

### **Beispiel-SQL-Call der gespeicherten Prozedur:**

```sql
EXEC SearchInAllTables 
    @SearchValue = 'Muster',
    @TableNameLike = 'PERS%',
    @OnlyTextColumns = 1,
    @MaxTables = 50;

