# Meteo Live

PWA meteorológica em português (Portugal), com mapa Windy incorporado e seleção de camadas:
- Chuva / radar
- Vento
- Nuvens
- Temperatura

Inclui dados atuais de temperatura, vento e humidade através da API Open-Meteo, localização do dispositivo, manifest PWA, service worker e ícone vetorial de 520 × 520.

## Publicação web
O workflow em `.github/workflows/pages.yml` publica automaticamente no GitHub Pages após ativação em **Settings → Pages → Source: GitHub Actions**.

## APK Android
O workflow `.github/workflows/android-apk.yml` compila uma aplicação Android que abre a versão web publicada da Meteo Live. Para gerar manualmente, abrir **Actions → Construir APK Meteo Live → Run workflow**. O ficheiro APK fica nos artefactos da execução, com o nome `Meteo-Live-APK`.

## Instalação PWA
Abrir o endereço GitHub Pages no Chrome Android e escolher **Instalar aplicação** ou **Adicionar ao ecrã inicial**.

Os mapas meteorológicos são fornecidos pelo Windy; os dados atuais pelo Open-Meteo; o mapa base por OpenStreetMap.