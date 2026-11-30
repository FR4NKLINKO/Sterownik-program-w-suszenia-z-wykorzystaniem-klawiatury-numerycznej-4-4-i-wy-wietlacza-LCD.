☀️ Arduino SmartDry
Smart Drying System – Arduino Uno

<p align="center">
<strong>Inteligentny sterownik programów suszenia oparty na Arduino Uno</strong>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Platform-Arduino_Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
<img src="https://img.shields.io/badge/Language-C%2B%2B-blue?style=for-the-badge&logo=cplusplus" />
<img src="https://img.shields.io/badge/Display-LCD_16x2-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

📌 O projekcie

Arduino SmartDry to projekt sterownika urządzenia umożliwiającego wybór i uruchomienie dwóch programów pracy silnika.

System wykorzystuje Arduino Uno, klawiaturę membranową 4×4 oraz wyświetlacz LCD 16×2. Użytkownik może wybrać odpowiedni program, a urządzenie automatycznie kontroluje czas jego wykonywania.

Logika programu została oparta na koncepcji Finite State Machine (FSM), czyli automacie skończonym.

⚙️ Wykorzystane komponenty
Komponent	Funkcja
Arduino Uno	Główny mikrokontroler
LCD 16×2	Wyświetlanie komunikatów
Klawiatura 4×4	Interfejs użytkownika
Silnik	Element wykonawczy
Przewody połączeniowe	Połączenia elektryczne
🎮 Dostępne programy
Program	Przycisk	Czas pracy
STANDARD	1	5 sekund
BAWEŁNA	2	3,5 sekundy
🕹️ Obsługa urządzenia
Po uruchomieniu Arduino urządzenie znajduje się w stanie wyłączonym.
Naciśnięcie 0 powoduje przejście do menu.
Użytkownik wybiera program:
1 – STANDARD
2 – BAWEŁNA
Silnik zostaje uruchomiony.
Po upływie określonego czasu silnik zostaje wyłączony.
Na wyświetlaczu pojawia się komunikat o zakończeniu programu.
Urządzenie powraca do stanu wyłączonego.

W menu można również nacisnąć 0 lub *, aby wrócić do stanu wyłączonego.

🔌 Konfiguracja pinów Arduino
Klawiatura 4×4
Pin Arduino	Funkcja
D2	Row 1
D3	Row 2
D4	Row 3
D5	Row 4
D6	Column 1
D7	Column 2
D8	Column 3
D9	Column 4
Pozostałe komponenty
Pin Arduino	Komponent
A4 (SDA)	LCD – SDA
A5 (SCL)	LCD – SCL
D10	Sterowanie silnikiem

LCD korzysta z biblioteki Adafruit_LiquidCrystal, a klawiatura z biblioteki Keypad.

🧠 Architektura programu

Program wykorzystuje cztery podstawowe stany:

STAN_WYLACZONY – urządzenie oczekuje na uruchomienie.
STAN_MENU – użytkownik wybiera program.
STAN_STANDARD – wykonywanie programu STANDARD.
STAN_BAWELNA – wykonywanie programu BAWEŁNA.

Czas pracy jest kontrolowany za pomocą funkcji millis(), co pozwala uniknąć blokowania głównej pętli programu podczas wykonywania programu suszenia.

📊 Diagram automatu stanów
mermaid
flowchart TD
    A([START]) --> B["STAN_WYLACZONY"]

    B -->|"0"| C["STAN_MENU"]

    C -->|"1"| D["STAN_STANDARD"]
    C -->|"2"| E["STAN_BAWELNA"]
    C -->|"0 lub *"| B

    D -->|"Uruchom silnik<br/>5 sekund"| F{"Czas >= 5000 ms?"}
    F -->|"Nie"| F
    F -->|"Tak"| G["Wyłącz silnik"]
    G --> H["Komunikat:<br/>Koniec STANDARD"]

    E -->|"Uruchom silnik<br/>3,5 sekundy"| I{"Czas >= 3500 ms?"}
    I -->|"Nie"| I
    I -->|"Tak"| J["Wyłącz silnik"]
    J --> K["Komunikat:<br/>Koniec BAWELNA"]

    H -->|"Po 1,5 sekundy"| B
    K -->|"Po 1,5 sekundy"| B

    style B fill:#334155,color:#fff,stroke:#64748b
    style C fill:#2563eb,color:#fff,stroke:#60a5fa
    style D fill:#15803d,color:#fff,stroke:#4ade80
    style E fill:#15803d,color:#fff,stroke:#4ade80
    style G fill:#b91c1c,color:#fff,stroke:#f87171
    style J fill:#b91c1c,color:#fff,stroke:#f87171

📂 Struktura projektu
text
Arduino-SmartDry/
│
├── README.md
├── SmartDry.ino
│
└── docs/
    └── state-diagram.md

🛠️ Możliwości rozwoju
Dodanie kolejnych programów pracy.
Możliwość ręcznego zatrzymania silnika.
Regulacja czasu pracy.
Dodanie czujnika temperatury.
Wyświetlanie pozostałego czasu programu.
👨‍💻 Technologie
Arduino Uno
C++
Arduino IDE
Finite State Machine (FSM)
LCD 16×2
Keypad 4×4

<p align="center">
<strong>Arduino SmartDry</strong><br/>
Projekt edukacyjny z zakresu programowania mikrokontrolerów i automatyki.
</p>
