# Исходные тексты библиотек Qt, используемых программой «ЭссоринДок (бесплатная)»

Выпуск: essorindoc-free-1.1-qt6.12.1 — для «ЭссоринДок (бесплатная)» (лицензионное соглашение ред. 1.1).
Библиотеки используются без изменений по GNU LGPL v3 (LICENSE.LGPL-3.0, вместе с GNU GPL v3 — LICENSE.GPL-3.0).

| Компонент | Версия в программе | Архив исходных текстов (приложен к выпуску) | Официальный источник |
|---|---|---|---|
| Qt (Core, Gui, Network, OpenGL, Qml, QmlMeta, QmlModels, QmlWorkerScript, Quick, Svg, Widgets; модуль Qt Image Formats — плагины plugins\imageformats\qicns, qtga, qtiff, qwbmp, qwebp) | 6.12.1 | qt-everywhere-src-6.12.1.tar.xz (444372928 байт) | https://download.qt.io/official_releases/qt/6.12/6.12.1/single/ |
| PySide6, shiboken6 | 6.12.1 | pyside-setup-everywhere-src-6.12.1.zip (23466149 байт) | https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/ |
| Qt Pdf (Qt6Pdf.dll — из пакета pyside6-pdf 6.12.1.140; плагин plugins\imageformats\qpdf.dll — из пакета pyside6-essentials 6.12.1) | 6.140.0 (версия обоих файлов 6.140.0.0) | qtwebengine-everywhere-src-6.140.0.tar.xz (582133608 байт) | https://download.qt.io/official_releases/qtwebengine/6.140/6.140.0/src/ |

Контрольные суммы — в SHA256SUMS (посчитаны по приложенным файлам при выкладке и сверены с файлами .sha256 / md5sums.txt
сайта download.qt.io).

Пакеты PyPI, из которых библиотеки взяты в программу, в выпуск не входят; их имена и sha256 — в REPLACING_QT.txt.
Пакет pyside6_addons 6.12.1 ставится вместе с PySide6, но в программу не входит (исключён при сборке).

Кроме библиотек Qt, в папке _internal\PySide6 лежит opengl32sw.dll — программный растеризатор OpenGL Mesa 11.2.2
(лицензия MIT) с LLVM 3.6.2 (University of Illinois/NCSA); он поставляется в составе пакета PySide6 и не относится к
Qt. Его исходные тексты: https://archive.mesa3d.org/older-versions/11.x/11.2.2/mesa-11.2.2.tar.xz и
https://releases.llvm.org/3.6.2/llvm-3.6.2.src.tar.xz; тексты лицензий — в THIRD_PARTY_NOTICES.txt программы.

Контрольные суммы sha256 архивов, скачанных с официальных адресов и сверенных с опубликованными суммами:
  qt-everywhere-src-6.12.1.tar.xz            cedb7a6dd4aec5d1c9d03df46028a523c9a274869528a6f3041667f47d14966f
  pyside-setup-everywhere-src-6.12.1.zip     caf0ce32dc884bd9da97b1d66a2a98a33b2d5dea0dfaf5fc8994e2719db79d9e
  qtwebengine-everywhere-src-6.140.0.tar.xz  82352854a1d01dfe6abeefaf023554e4722c1d7df48ba3ce0078f6c0a9c7e1a3
  mesa-11.2.2.tar.xz                         40e148812388ec7c6d7b6657d5a16e2e8dabba8b97ddfceea5197947647bdfb4
  llvm-3.6.2.src.tar.xz                      f60dc158bfda6822de167e87275848969f0558b3134892ff54fced87e4667b94
    (для LLVM опубликованной суммы нет; подпись .sig не проверялась)

Порядок замены библиотек в установленной программе — REPLACING_QT.txt.
