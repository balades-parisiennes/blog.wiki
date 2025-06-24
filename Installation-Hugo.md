# 🛠️ Tutoriel : Installer Hugo sur Windows avec `winget`

## 📦 Prérequis

- Windows 10 ou 11 à jour
- Terminal (`cmd` ou `PowerShell`)
- `winget` installé par défaut (sinon [installer App Installer](https://apps.microsoft.com/store/detail/app-installer/9NBLGGH4NNS1))

---

## ✅ Étape 1 : Installer Hugo avec `winget`

1. Ouvre PowerShell ou le terminal Windows

2. Installe Hugo Extended :
   ```powershell
   winget install Hugo.Hugo.Extended

3. dans powershell vérifie que tout fonctionne :
```powershell 
hugo version
```

## ❌ Si tu obtiens une erreur de type :

```powershell 
'hugo' n’est pas reconnu en tant que commande interne...
```

1. Copie le chemin vers le dossier bin contenant hugo.exe, par exemple :

```
C:\Users\PC\AppData\Local\Microsoft\WinGet\Packages\Hugo.Hugo.Extended_Microsoft.Winget.Source_8wekyb3d8bbwe\Hugo\bin
```

2. Ouvre les Variables d’environnement :

Touche Windows → cherche variables d’environnement
Clique sur Path (dans les variables utilisateur) > Modifier > Nouveau
Colle le chemin ci-dessus → Valide → Redémarre ton terminal.