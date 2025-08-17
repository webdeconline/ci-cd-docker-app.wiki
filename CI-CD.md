# CI/CD Pipeline met Docker & GitHub Actions

## Wat is CI/CD?
  - CI = continious integration : elke keer als je code wijzigt dan wordt die automatisch getest of gebouwd
  - CD = continous deployment : als de testen goed zijn dan word de code vanzelf terug live gezet

In deze project gebruik ik github actions als CI/CD tool en docker om een image van mijn app te bouwen en te posten op docker hub

## Wat zijn de voordelen van CI/CD?
  - automatisch bouwen
  - je moet niet manueel docker builds of deploys doen


## Hoe het ik het aangepakt?
  - Ik heb een eenvoudige python flask wrebapp gebruikt in visual studio code
  - Code aangepast naar mijn goesting
  - Ik heb een dockerfile aangemaakt zodat mijn app in een container kan draaien
  - Ik heb een docker hub account aangemaakt en gekoppeld aan mijn github project
  - Ik heb met github actions een workflow ingesteld die bij elke push een docker image bouwt en publiceert
  - Ik heb voor heel mijn project git bash gebruik om mijn code te pushen naar github

    (voor de gebruikte code van mijn app en bestanden en github en docker , zie bijlage"

![docker-publish](https://github.com/user-attachments/assets/2931d48b-dddf-48b8-ac51-95a7e809841e)
![app](https://github.com/user-attachments/assets/e7ebb8ad-80e1-40b6-bb0d-92cdf1ca00b5)
![dockerfile](https://github.com/user-attachments/assets/81e0ec44-14d0-4064-8ca1-926d28fa2780)
![github](https://github.com/user-attachments/assets/55aea26f-45d8-4e51-a5bf-b01cb72351d5)
![docker](https://github.com/user-attachments/assets/7a885eaf-a3ca-4142-8d98-56b32f67f6f6)


