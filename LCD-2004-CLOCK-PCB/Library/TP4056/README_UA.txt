TP4056 із Lilka v2 — бібліотеки KiCad
Джерело: lilka-dev/lilka, hardware/v2, гілка main; отримано 2026-10-13.

У схемі: J4, готовий зарядний модуль із захистом.
Символ: connector:Charge_Controller_TP4056
Футпрінт: Connectors:Charge_Controller_TP4056_4pin

Вміст:
symbols/connector.kicad_sym — оригінальна бібліотека символів Lilka.
footprints/Connectors.pretty/Charge_Controller_TP4056_4pin.kicad_mod — посадкове.
3dmodels/tp4056_pcb_asm.stp — модель готового модуля.
README_UA.txt — ця інструкція.

ПІДКЛЮЧЕННЯ ДО ПРОЄКТУ
1. Розпакувати папку Lilka_TP4056 поряд із вашим .kicad_pro.
   Не перейменовувати цю папку: шлях до 3D-моделі вже налаштований на неї.

2. У редакторі схеми:
   Налаштування / Preferences → Керування бібліотеками символів / Manage Symbol Libraries.
   Вкладка «Бібліотеки проєкту / Project Specific Libraries».
   Додати наявну бібліотеку (значок папки):
   ${KIPRJMOD}/Lilka_TP4056/symbols/connector.kicad_sym
   Назва бібліотеки: connector.
   Якщо така назва вже зайнята вашим іншим файлом, залиште його й додайте цю бібліотеку
   під унікальною назвою Lilka_Connector; тоді шукайте Lilka_Connector:Charge_Controller_TP4056.

3. У редакторі PCB:
   Налаштування / Preferences → Керування бібліотеками посадкових місць / Manage Footprint Libraries.
   Вкладка бібліотек ПРОЄКТУ.
   Додати бібліотеку — вибрати ПАПКУ:
   ${KIPRJMOD}/Lilka_TP4056/footprints/Connectors.pretty
   Назва бібліотеки: Connectors.
   Якщо назва зайнята, використайте Lilka_Connectors і цей префікс у полі Footprint.

4. На схемі натиснути A, додати Charge_Controller_TP4056 із підключеної бібліотеки.
   У властивостях символу (E):
   Value = TP4056
   Footprint = Connectors:Charge_Controller_TP4056_4pin
   В оригінальній бібліотеці символ за замовчуванням посилається на інший,
   несумісний із цим архівом за назвою футпрінт Charge_Controller_TP4056;
   ТОМУ явно призначте саме варіант _4pin, як у схемі Lilka.

5. 3D-модель вже прописана у футпрінті:
   ${KIPRJMOD}/Lilka_TP4056/3dmodels/tp4056_pcb_asm.stp
   Збережені параметри оригіналу:
   offset X=14, Y=-8.5, Z=1.5 мм; scale 1/1/1; rotation Z=-90°.
   Якщо модель не з’явилася: властивості футпрінта → вкладка 3D Models,
   перевірити цей шлях.

ПІНИ Й ГЕОМЕТРІЯ
1 IN+  : координати площадки (1.5, 1.6) мм
2 IN−  : (1.5, 15.6) мм
3 OUT+ : (24.5, 1.6) мм
4 OUT− : (24.5, 15.6) мм
Відстані між центрами: 23 мм по X, 14 мм по Y.
Площадки 1.7×1.5 мм, отвори 1 мм.
Виводи батареї B+/B− у цьому чотириконтактному символі не представлені;
батарея підключається на самому зарядному модулі.
Це бібліотеки готового Micro-USB модуля, наведеного у BOM Lilka.
Геометрію конкретного Type-C модуля цими файлами не підтверджено.

ЄДИНА ПРАВКА У ФУТПРІНТІ
Переналаштовано шлях до 3D-моделі на папку Lilka_TP4056.
Символи, геометрія посадкового та налаштування положення 3D збережені.

ДЖЕРЕЛА Й КОНТРОЛЬНІ SHA GIT BLOB
https://github.com/lilka-dev/lilka/blob/main/hardware/v2/main.kicad_sch
sha: ead800f1dd7f9dfc4ffd413d6647cf5a51ae847f
https://github.com/lilka-dev/lilka/blob/main/hardware/v2/symbols/connector.kicad_sym
sha: a3f559a7c179e2904367b5e2aae6c5b50837a082
https://github.com/lilka-dev/lilka/blob/main/hardware/v2/footprints/Connectors.pretty/Charge_Controller_TP4056_4pin.kicad_mod
sha ОРИГІНАЛУ: 1d09e9aad08a7a33bf582d85f10bc576d12256f3
https://github.com/lilka-dev/lilka/blob/main/hardware/v2/3dmodels/tp4056_pcb_asm.stp
sha: 1a6dd7c17ba3b193d77c2f3b59d97799d0af8a68

