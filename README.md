<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Exesnik/Exesnik/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Exesnik/Exesnik/output/github-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/Exesnik/Exesnik/output/github-snake-dark.svg" />
  </picture>
</div>

<br/>

<div align="center">
  <h1>Николай Моисеенко</h1>
  <p>
    <a href="https://git.io/typing-svg">
      <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=238636&center=true&vCenter=true&width=580&lines=Unity+%2F+XR+(AR+%26+VR)+Developer;C%23+%7C+OpenXR+%7C+ARFoundation;On-Device+Computer+Vision+(Unity+Sentis);Industrial+Simulators+%26+Mobile+AR" alt="Typing SVG" />
    </a>
  </p>
  <p>
    <a href="https://t.me/HoroshyiChelovechek"><img src="https://img.shields.io/badge/Telegram-@HoroshyiChelovechek-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
    <a href="mailto:exesnik2002@gmail.com"><img src="https://img.shields.io/badge/Gmail-exesnik2002@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>
    <a href="https://github.com/Exesnik"><img src="https://img.shields.io/badge/Location-Samara%2C%20Russia-238636?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" /></a>
  </p>
</div>

---

## Обо мне

Делаю интерактивные 3D/AR/VR-приложения, симуляторы и прикладные системы компьютерного зрения. Коммерческий опыт больше 3.5 лет (C#, Unity, XR, Python).

Образование:
- Магистратура (2024–2026/2027, пишу диссертацию): Самарский государственный технический университет (СамГТУ), ИАИТ, направление «Программная инженерия». Тема: интеграция локальных моделей компьютерного зрения (YOLOv8 / ONNX / Unity Sentis) в AR-системы.
- Бакалавриат (2020–2024): Тольяттинская академия управления (ТАУ), «Прикладная информатика (в экономике)». ВКР: мобильное AR-приложение «Карта Солнечной системы» (Unity, ARFoundation/ARCore).

В коде держу простую компонентную архитектуру (ООП, SOLID, Scriptable Objects, JSON-конфиги). Асинхронную логику пишу на Coroutines и DOTween, чтобы не ловить race conditions. На мобильных устройствах и автономных VR-шлемах слежу за LOD, нагрузкой в Update и GC Alloc.

---

## Стек

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=unity,cs,dotnet,androidstudio,py,pytorch,opencv,git,github,vscode" alt="Tech Stack Icons" />
  </a>
</div>

<br/>

### Core и Game Engine
![Unity](https://img.shields.io/badge/Unity-2021%20%7C%202022%20%7C%20Unity%206-000000?style=flat&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET%20Framework%20/%20Core-239120?style=flat&logo=dotnet&logoColor=white)
![Android](https://img.shields.io/badge/Android%20SDK-Target%20Platforms-3DDC84?style=flat&logo=android&logoColor=white)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?style=flat&logo=git&logoColor=white)

- Unity: 2021 LTS, 2022 LTS, Unity 6
- C# / .NET: ООП, SOLID, Scriptable Objects, C# Events/Actions, Coroutines, DOTween, JSON
- UI: uGUI (Canvas как основной инструмент), UI Toolkit
- Оптимизация: Unity Profiler, контроль GC Alloc, LOD, регулировка частоты вызовов в Update

### XR (AR и VR)
- AR: ARFoundation, ARCore (Plane Detection, Raycasting, Object Tracking, привязка 3D-моделей)
- VR: OpenXR, XR Interaction Toolkit (XRI), AutoHand, Meta Quest SDK, Pico XR SDK
- Интерфейс и комфорт: World-Space UI, Billboarding, снижение Motion Sickness

### Прикладной AI и автоматизация
- Computer Vision: YOLOv8 (детекция объектов и микроэлектроники), PyTorch, OpenCV, разметка датасетов (Label Studio, Roboflow, CVAT)
- Инференс: Unity Sentis, ONNX Runtime (локальный офлайн-запуск на смартфоне без облака)
- MCP и агенты: настроил open-source MCP-серверы (unity-mcp, Godot, DaVinci Resolve) для подключения LLM-агентов к редактору и ускорения сборки сцен

---

## Проекты

| Проект | Стек | Что внутри | Код |
|:---|:---|:---|:---:|
| [AR Drone Trainer](https://github.com/Exesnik/ar-drone-soldering-trainer) | Android<br/>Unity Sentis<br/>YOLOv8 | Локальный GPU-инференс в Unity Sentis<br/>Фильтр детекций (NMS по классам)<br/>FSM шагов пайки на корутинах | [![Code](https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github)](https://github.com/Exesnik/ar-drone-soldering-trainer) |
| [Solar System AR](https://github.com/Exesnik/solar-system-ar-app) | Android<br/>ARFoundation<br/>ARCore | Поиск горизонтальных плоскостей<br/>Расчёт орбит с учётом `lossyScale`<br/>Анимации DOTween и карточки планет | [![Code](https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github)](https://github.com/Exesnik/solar-system-ar-app) |
| [VR Mechanics Kit](https://github.com/Exesnik/vr-mechanics-interaction-kit) | Meta Quest, Pico<br/>OpenXR<br/>PhysX | Хват с оффсетом `_primaryGrabPoint`<br/>`MovePosition` / `MoveRotation` в FixedUpdate<br/>Динамический LOD для автономных шлемов | [![Code](https://img.shields.io/badge/GitHub-Repository-181717?style=flat&logo=github)](https://github.com/Exesnik/vr-mechanics-interaction-kit) |

---

## Языки

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Exesnik&layout=compact&theme=github_dark&hide_border=true&title_color=238636&text_color=c9d1d9&bg_color=0d1117" alt="Top Languages" />
</div>

---

## Контакты
- Telegram: [@HoroshyiChelovechek](https://t.me/HoroshyiChelovechek)
- Email: [exesnik2002@gmail.com](mailto:exesnik2002@gmail.com)
- Локация: Самара (офис, гибрид, удалённо, готов к переезду и командировкам)
