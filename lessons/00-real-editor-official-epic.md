# 00. Реальный Blueprint Editor — LaunchPad (официальный пример Epic)

**Доказательство происхождения:** все изображения ниже являются ссылками на **настоящие скриншоты** из [оригинального руководства Epic Games](https://dev.epicgames.com/documentation/unreal-engine/quick-start-guide-for-blueprints-visual-scripting-in-unreal-engine). Это **не** скриншоты нашего проекта и **не** изображения `BP_Lamp`.

> Изображения загружаются непосредственно с официального CDN Epic, **не копируются** в этот репозиторий. Если ссылка на изображение недоступна, открой оригинальный урок по ссылке. Указания Epic могут относиться к более раннему шаблону/версии UE, поэтому интерфейс твоей версии может отличаться.

## 1. Открытый Blueprint Editor

![Скриншот Epic: Открытый Blueprint Editor](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/4574d6aa-1201-4ad8-bc8b-a67ad3bb70a9/bpqs_4_step2.png)

[Открыть исходное изображение Epic](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/4574d6aa-1201-4ad8-bc8b-a67ad3bb70a9/bpqs_4_step2.png)

Панель Components и Blueprint Editor для LaunchPad.

## 2. Реальный узел On Component Begin Overlap

![Скриншот Epic: Реальный узел On Component Begin Overlap](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/952a26e9-9ca1-478e-9455-b6171347c9b7/bpqs_4_step7.png)

[Открыть исходное изображение Epic](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/952a26e9-9ca1-478e-9455-b6171347c9b7/bpqs_4_step7.png)

Событие OnComponentBeginOverlap в Event Graph.

## 3. Реальная проверка Branch

![Скриншот Epic: Реальная проверка Branch](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/ba103957-803c-48bd-a3c3-cb1e8dd2443b/bpqs_5_step8.png)

[Открыть исходное изображение Epic](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/ba103957-803c-48bd-a3c3-cb1e8dd2443b/bpqs_5_step8.png)

Подключение Boolean-условия к Branch.

## 4. Объекты в Level

![Скриншот Epic: Объекты в Level](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/b15f84c1-08fd-44aa-9d57-9c1db6c64eea/bpqs_6_step7.png)

[Открыть исходное изображение Epic](https://d1iv7db44yhgxn.cloudfront.net/documentation/images/b15f84c1-08fd-44aa-9d57-9c1db6c64eea/bpqs_6_step7.png)

Размещение нескольких LaunchPad на уровне.

## Практика

1. Открой [официальный Quick Start Epic](https://dev.epicgames.com/documentation/unreal-engine/quick-start-guide-for-blueprints-visual-scripting-in-unreal-engine) и создай LaunchPad по шагам источника.
2. В настоящем Event Graph добавь событие **On Component Begin Overlap**, сравнение **Other Actor** и **Get Player Pawn**, а затем **Branch**.
3. Сверь пины и соединения на скриншоте именно с **LaunchPad**, скомпилируй и проверь поведение в Play согласно руководству.

## Что уже проверено / не проверено

- Источник иллюстраций: официальное руководство Epic, указанные иллюстрации связаны с соответствующими шагами.
- Исполнение на нашем UE5 проекте: **не проверено**.
- Граф для `BP_Lamp`: **пока нет подлинных скриншотов**, не подменяй их изображениями LaunchPad.

**Правило курса:** у каждого Blueprint-узла в уроке должен быть свой соответствующий реальный снимок. Если его нет, урок остаётся DRAFT.
