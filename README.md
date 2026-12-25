# CyberFirePulse | Android Applications

Updates and releases for CyberFirePulse's Android apps. Each app has its own folder below with an `update.json`
that the app itself checks for new versions. Installing an app happens through its own release page or installer;
this repository only serves the update information and release notes.

| App | Folder | Notes |
| --- | --- | --- |
| Bijbelstudie | [Bijbelstudie](Bijbelstudie) | [Android 3.1 downloaden](https://github.com/cyberfirepulse/Android/releases/download/Bijbelstudie-v3.1/Bijbelstudie-3.1.apk) |
| AMH — Academy Management Hub (CyberQuiz) | [`CyberQuiz`](CyberQuiz) | Training and assessment app for cybersecurity courses. |
| Camera-Coach | [`CameraCoach`](CameraCoach) | Current. |
| | [`CameraWeerCoach`](CameraWeerCoach) | Fallback only, for installs from before the English rename. Keep. |
| BushCraft-Pro | [`BushCraft-Pro`](BushCraft-Pro) | Outdoor survival guide with plant recognition. |
| Weather-Extremes | [`Weather-Extremes`](Weather-Extremes) | Current. |
| | [`Weer-Extremen`](Weer-Extremen) | Fallback only, for installs from before the English rename. Keep. |
| CFP Weather | [`CFP-Weather`](CFP-Weather) | Weather forecasts and alerts. |
| CyberFirePulse News | [`CyberFirePulse-News`](CyberFirePulse-News) | Cybersecurity news aggregator. |
| Global News Monitor | [`Global-News-Monitor`](Global-News-Monitor) | General news aggregator. |
| SciencePulse | [`SciencePulse`](SciencePulse) | Science news aggregator. |

### A note on the "fallback" folders

Two apps were renamed to an English folder name after their first releases. The app itself always checks the new
name first; the old folder is kept only so that devices that installed an earlier version (which still check the
old URL) keep receiving `update.json`. Removing an old folder would stop updates reaching those older installs —
don't delete these without first checking the app's own updater source for an `OLD_UPDATE_URL`.

### Contact

Questions about any of these apps: [cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com)

---

# CyberFirePulse | Android-applicaties

Updates en releases voor de Android-apps van CyberFirePulse. Elke app heeft hieronder een eigen map met een
`update.json` waar de app zelf op nieuwe versies controleert. Installeren gaat via de eigen releasepagina of
installatiebestand van de app; deze repository dient alleen voor de update-informatie en releasenotities.

| App | Map | Toelichting |
| --- | --- | --- |
| AMH — Academy Management Hub (CyberQuiz) | [`CyberQuiz`](CyberQuiz) | Trainings- en toetsapp voor cybersecurityonderwijs. |
| Camera-Coach | [`CameraCoach`](CameraCoach) | Actueel. |
| | [`CameraWeerCoach`](CameraWeerCoach) | Alleen reserve, voor installaties van vóór de Engelse naamswijziging. Niet verwijderen. |
| BushCraft-Pro | [`BushCraft-Pro`](BushCraft-Pro) | Survivalgids met plantherkenning. |
| Weather-Extremes | [`Weather-Extremes`](Weather-Extremes) | Actueel. |
| | [`Weer-Extremen`](Weer-Extremen) | Alleen reserve, voor installaties van vóór de Engelse naamswijziging. Niet verwijderen. |
| CFP Weather | [`CFP-Weather`](CFP-Weather) | Weersverwachtingen en waarschuwingen. |
| CyberFirePulse News | [`CyberFirePulse-News`](CyberFirePulse-News) | Cybersecurity-nieuwsverzamelaar. |
| Global News Monitor | [`Global-News-Monitor`](Global-News-Monitor) | Algemene nieuwsverzamelaar. |
| SciencePulse | [`SciencePulse`](SciencePulse) | Wetenschapsnieuwsverzamelaar. |

### Over de "reserve"-mappen

Twee apps zijn na hun eerste releases hernoemd naar een Engelse mapnaam. De app zelf controleert altijd eerst de
nieuwe naam; de oude map blijft staan zodat toestellen met een eerdere versie (die nog naar de oude URL kijken)
hun `update.json` blijven ontvangen. Een oude map verwijderen stopt updates voor die oudere installaties — controleer
eerst de updater-broncode van de app zelf op een `OLD_UPDATE_URL` voordat zoiets verwijderd wordt.

### Contact

Vragen over een van deze apps: [cyberfirepulse@gmail.com](mailto:cyberfirepulse@gmail.com)
