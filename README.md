# NetworkingAsyncAwaitPackage

*Support du cursus « Concepteur Développeur d'Applications, spécialité iOS ». Code écrit par moi.*

Package Swift léger pour les appels HTTP. Il remplace le code réseau répétitif par deux appels génériques en `async/await`.

## Fonctionnalités

- `getData(from:)` : requête GET et décodage JSON générique
- `postData(from:content:)` : requête POST avec un corps JSON
- Enum `Method` : GET, POST, PUT, DELETE
- Erreurs typées avec `NetworkServiceError` : URL invalide, code de réponse invalide
- Décodage tolérant : les clés `snake_case` deviennent du `camelCase`

## Installation

Dans Xcode : `File` > `Add Package Dependencies`, puis colle l'URL du dépôt.

Ou dans un `Package.swift` :

```swift
.package(url: "https://github.com/Julie-Clz/NetworkingAsyncAwaitPackage.git", from: "1.0.0")
```

## Utilisation

```swift
import NetworkingAsyncAwaitPackage

struct User: Decodable {
    let id: Int
    let name: String
}

let network = NetworkingAsyncAwaitPackage()
let user: User = try await network.getData(from: "https://api.example.com/user/1")
```

## Environnement

- Swift 5.7 et plus
- iOS 13 et plus
- Aucune dépendance externe

## Tests

Le dossier `Tests/` contient un test de départ. Lance-le avec `Cmd + U` dans Xcode.

## Auteure

Julie Collazos
