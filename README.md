# Kuruxu

[![App Store](https://img.shields.io/badge/App%20Store-Kuruxu-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/us/app/kuruxu-astronomia-ind%C3%ADgena/id6755314638)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS_18%2B-000000?style=for-the-badge&logo=apple&logoColor=white)
![ARKit](https://img.shields.io/badge/ARKit-000000?style=for-the-badge&logo=apple&logoColor=white)
![License](https://img.shields.io/github/license/DalPra0/Kuruxu?style=for-the-badge)

Brazilian indigenous astronomy in augmented reality. You print a set of star cards, point the camera at them and watch the Tupi-Guarani constellations form in AR, together with the legends behind them. Built by a team of three and published on the App Store (under another person's developer account).

<p>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/e4/01/48/e4014823-941c-36c9-8da0-2e4edcfbb4e7/tela_25.jpg/300x650bb.jpg" width="200" alt="Home"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/8c/cd/99/8ccd994c-b41f-4715-3030-bf41062903e5/tela_26.jpg/300x650bb.jpg" width="200" alt="AR constellation"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/0b/7b/a6/0b7ba69e-4c5e-0fb6-6c4d-bd2f4822eed6/tela_27.jpg/300x650bb.jpg" width="200" alt="Constellation story"/>
</p>

## How it works
1. Download the PDF and print the star cards (the app opens it in an in-app PDF viewer).
2. Choose a constellation.
3. Point the camera at the cards on the table.
4. The app detects the cards, connects the stars in AR and reveals the full constellation.

## How the detection works
The interesting part is turning ten loose printed cards into one constellation. The code lives in `Jacus&Jaguaras/Views/AR/`.

- **Card recognition.** `ARSessionManager` loads the AR resource group `Cartas` from the asset catalog (each card has a physical size) and starts an `ARWorldTrackingConfiguration` with those images as `detectionImages`. Images without a valid physical size are skipped.
- **Pattern matching.** A `ConstellationPattern` maps each card name to a star index and lists which stars connect. `ARConstellationDetector` reads the world position of every detected `ARImageAnchor` and only matches when **all ten cards** are visible.
- **Geometry check.** For each connection, the distance between the two cards must fall between 0.10 m and 0.55 m, and at least 80% of the connections have to pass. That tolerates a slightly crooked layout but rejects cards thrown far apart.
- **Drawing.** `ARConstellationLineRenderer` places a marker on every card and draws the lines between connected stars as SceneKit nodes. When a card is lost, the detector fires `onConstellationLost` and the markers and lines are cleared.

## How it is built
- **ARKit and SceneKit** (`ARSCNView`) for tracking and rendering. `ARSessionManager`, `ARConstellationDetector`, `ARConstellationLineRenderer`, `ARFeedbackManager`, `ARModelManager` and `ARUIManager` split the rest.
- **SwiftUI** for the screens (`Views/Home`, `Views/OnBoarding`) with UIKit where AR needs it. **TipKit** for hints, **PDFKit** for the card PDF.
- **Content.** `DataModel` in `Models/CardModel.swift` holds the constellations (title, legend, colors). The first one, *Anta do Norte*, starts unlocked and finishing one unlocks the next.
- No third-party packages.

```text
Jacus&Jaguaras/
  App/            app entry point
  Models/         CardModel (constellation content and unlock state)
  Views/AR/       detection, rendering, session, feedback
  Views/Home/     constellation list and details
  Views/OnBoarding/  onboarding and PDF viewer sheet
  Resources/      assets, 3D models, TipKit tips
```

## Run it
ARKit does not run on the simulator, so use a physical iPhone.

1. Open `Jacus&Jaguaras.xcodeproj` in Xcode and pick your team under *Signing & Capabilities*.
2. Run on an iPhone with iOS 18.0 or later and allow camera access.
3. Print the card PDF from the onboarding screen, lay the cards on a flat surface and point the camera at them.

## Limits worth knowing
- The detector currently ships one pattern, a ten-card constellation. The other constellations in the list are unlocked in the UI, but adding one means adding another `ConstellationPattern`.
- There is no automated test target in the repository.
- The Xcode project is still named `Jacus&Jaguaras`, the app's working title.

## Team
Three contributors (see the contributors list). [Lucas Dal Pra Brascher](https://dalpra0.dev) is one of them.

## License
MIT. See [LICENSE](LICENSE).
