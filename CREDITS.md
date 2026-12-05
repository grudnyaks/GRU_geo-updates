# CREDITS

## Текстуры реалистичной Земли

- **Дневная поверхность:** NASA Earth Observatory, **Blue Marble: Next Generation with Topography**, август 2004 — https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/
- **Исходник NASA:** `world.topo.200408.3x21600x10800.jpg`, 21600 × 10800 пикселей. Из него без искусственной дорисовки деталей подготовлены `earth-daymap-hd.jpg` (8192 × 4096) и `earth-daymap.jpg` (4096 × 2048).
- **Ночные огни, облака, нормали и отражение:** Solar System Scope — https://www.solarsystemscope.com/textures/
- **Исходные файлы Solar System Scope:** `8k_earth_nightmap.jpg`, `8k_earth_clouds.jpg`, `8k_earth_normal_map.tif`, `8k_earth_specular_map.tif`.
- **Лицензия текстур Solar System Scope:** Creative Commons Attribution 4.0 International — https://creativecommons.org/licenses/by/4.0/
- **Изменения:** ночная поверхность сохранена в 8192 × 4096 для устройств с достаточной памятью; подготовлена мобильная версия 4096 × 2048. Облака и карта нормалей оптимизированы до 4096 × 2048; из карты отражения создана карта шероховатости 2048 × 1024, чтобы океан и суша по-разному отражали свет. Цвет ночной подсветки настраивается шейдером.
- **Локальные файлы:** `web-src/assets/earth-daymap-hd.jpg`, `earth-nightmap-hd.jpg`, `earth-daymap.jpg`, `earth-nightmap.jpg`, `earth-clouds.jpg`, `earth-normal.jpg`, `earth-roughness.jpg`.

Атрибуция также доступна в приложении: **Профиль → сведения под номером версии**.

## 3D-движок

- **Three.js и OrbitControls**, Copyright 2010–2025 Three.js Authors.
- **Лицензия:** MIT — https://opensource.org/license/mit
- Полный текст лицензии включён в комментарий в начале автономного `web/index.html`.

## Остальные данные

Источники данных стран, исторических границ и шрифтов перечислены в `README.md`.
