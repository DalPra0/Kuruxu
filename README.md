# Kuruxu

[![App Store](https://img.shields.io/badge/App%20Store-Kuruxu-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/us/app/kuruxu-astronomia-ind%C3%ADgena/id6755314638)

Brazilian indigenous astronomy in augmented reality. You print a set of star cards, point the camera at them and watch the Tupi-Guarani constellations form in AR, together with the legends behind them. Built by a team of three and published on the App Store (under another person's developer account).

<p>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/e4/01/48/e4014823-941c-36c9-8da0-2e4edcfbb4e7/tela_25.jpg/300x650bb.jpg" width="200" alt="Home"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/8c/cd/99/8ccd994c-b41f-4715-3030-bf41062903e5/tela_26.jpg/300x650bb.jpg" width="200" alt="AR constellation"/>
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/0b/7b/a6/0b7ba69e-4c5e-0fb6-6c4d-bd2f4822eed6/tela_27.jpg/300x650bb.jpg" width="200" alt="Constellation story"/>
</p>

## How it works
1. Download the PDF and print the star cards.
2. Choose a constellation.
3. Point the camera at the cards on the table.
4. The app detects the cards, connects the stars in AR and reveals the full constellation.

## How it is built
- **ARKit and RealityKit**: card detection (`ARConstellationDetector`), line rendering between stars (`ARConstellationLineRenderer`), user feedback and model/session managers, all under `Views/AR/`.
- Image recognition uses RealityKit's native ML training for the cards.
- **SwiftUI and UIKit**, onboarding with an in-app PDF viewer for the cards, and TipKit hints.
- Requires iOS 18.0 or later.
- The Xcode project is still named `Jacus&Jaguaras`, the app's working title.

## Team
Three contributors (see the contributors list). [Lucas Dal Pra Brascher](https://dalpra0.dev) is one of them.
