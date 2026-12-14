# Промпт для диффузионной генерации дорожных кадров RDD2022 (50 кадров)

## Базовый шаблон промпта

```text
Photorealistic 16:9 dashcam road photograph matching the RDD2022 road damage dataset style.
Camera: smartphone/dashcam mounted behind a car windshield, looking forward down a weathered gray asphalt road, minimal dark car dashboard edge at the very bottom, authentic dashcam lens sharpness, slight sensor/JPEG grain, natural muted colors.

Environment: {REGION_ENV}
Lighting & weather ({SCENARIO}): {LIGHTING_WEATHER}
Road surface defects on the driving lane (clear, realistic, natural wear):
{DEFECTS_LIST}

Strict constraints: NO text, NO watermarks, NO bounding boxes, NO overlays, NO CGI or glossy look.
```

## Матрица покрытия (150 кадров: `syn_001`–`syn_150`)
- **Сценарии:** `100 typical` (66,7 % — ровный дневной/пасмурный свет, сухой или слегка влажный асфальт) + `50 edge` (33,3 % — длинные тени от деревьев/зданий, контровый утренний/вечерний свет, мокрый асфальт после дождя, низкий контраст, несколько дефектов в одном кадре).
- **Регионы (по распределению RDD2022):**
  1. Япония (пригородные и городские улицы, столбы, узкие тротуары)
  2. Европа / Италия (городские улицы с припаркованными авто, загородные двухполосные дороги)
  3. Чехия / Центральная Европа (региональные двухполосные трассы, жилые районы)
  4. США (широкие пригородные проспекты с двойной жёлтой разметкой)
  5. Норвегия / Северная Европа (холодный свет, асфальт после зимы)
  6. Индия (плотная пригородная застройка, изношенный асфальт)
- **Дефекты (упор на редкие `D10` и `D40` + комбинации):**
  - `D00` — продольная трещина вдоль направления полосы;
  - `D10` — поперечная трещина поперёк полосы;
  - `D20` — сетка соединённых трещин (alligator cracking);
  - `D40` — яма с разрушенными краями асфальта.
- **Авторазметка и контроль:** для каждого кадра строится координатная сетка (10 % × 10 %), выполняется разметка видимых дефектов по кодбуку RDD2022 в формате YOLO (`0=D00, 1=D10, 2=D20, 3=D40`), затем кадр проходит общий валидатор (`JPEG`, границы YOLO, `SHA-256`, `dHash` радиуса 4) и добавляется в `data/rdd_5k_syn/manifest.json`.
