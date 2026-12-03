# Biblioteca Manager (PAO)

<p>
  <img alt="C++17" src="https://img.shields.io/badge/C++17-5b21b6?style=flat-square" />
  <img alt="Qt 6" src="https://img.shields.io/badge/Qt_6-161124?style=flat-square&logo=qt&logoColor=c084fc" />
  <img alt="qmake" src="https://img.shields.io/badge/qmake-161124?style=flat-square" />
  <img alt="JSON" src="https://img.shields.io/badge/JSON-161124?style=flat-square&logo=json&logoColor=c084fc" />
</p>

Desktop multimedia library manager built with C++17 and Qt 6 Widgets for the Object-Oriented Programming (*Programmazione ad Oggetti*) course at the University of Padua. It catalogs books, films, and journal articles through a polymorphic domain model separated from the Qt GUI, with live filtering and JSON persistence.

## Features

- **Polymorphic media catalog:** Supports books (`Libro`: author, publisher, pages, ISBN check, genre), films (`Film`: director, cast list, duration, MPAA rating, studio), and journal articles (`Articolo`: author list, journal, volume/issue/pages, publication date, DOI check).
- **Real-time search and filtering:** Combines text search across fields with composable filters for media type, publication year range, and type-specific attributes (`FiltroTipo`, `FiltroAnno`, `FiltroCriterio`, `FiltroComposto`, `FiltroNegato`).
- **Card-based Qt Widgets UI:** Displays items as interactive `MediaCard` tiles styled with Qt's `Fusion` theme and `styles/styles.css`, alongside collection counters, an inline create/edit panel, and debounced input validation (`QTimer`).
- **JSON persistence and export:** Loads, validates, saves, and exports collections in structured JSON (`JsonManager`, with sample entries provided in `data.json`), plus CSV export (`exportToCSV`).

## Architecture & design patterns

The codebase separates domain logic (`modello_logico/`), JSON I/O (`json/`), and Qt presentation (`interfaccia/`):

```mermaid
classDiagram
    class Media {
        <<abstract>>
        +getTitolo() QString
        +getAnno() int
        +clone()* unique_ptr~Media~
        +toJson()* QJsonObject
        +isValid() bool
    }
    class Libro
    class Film
    class Articolo
    class Collezione {
        +addMedia(unique_ptr~Media~)
        +filterMedia(unique_ptr~FiltroStrategy~)
        +saveToFile(QString) bool
        +loadFromFile(QString) bool
    }
    class FiltroStrategy {
        <<abstract>>
        +matches(Media*) bool
        +clone()* unique_ptr~FiltroStrategy~
    }
    class JsonManager {
        +saveCollection() bool
        +loadCollection() vector
        +exportToCSV() bool
    }
    class MediaFactory
    class MainWindow
    class MediaCard

    Media <|-- Libro
    Media <|-- Film
    Media <|-- Articolo
    Collezione o-- Media : owns via unique_ptr
    Collezione *-- JsonManager : uses
    Collezione ..> FiltroStrategy : filters with
    MediaFactory ..> Media : instantiates
    MainWindow o-- Collezione : observes signals
    MainWindow *-- MediaCard : renders cards
```

Key design patterns verified in source:

- **Polymorphism & RAII ownership:** `Media` defines pure virtual serialization, cloning, display, and criteria matching (`modello_logico/media.h`), owned cleanly via `std::unique_ptr<Media>` inside `Collezione`.
- **Template Method:** `Media::isValid()` and `Media::isCompleteAndValid()` delegate type-specific rules to `validateSpecificFields()` and search indexing to `getSearchableText()`.
- **Strategy, Composite & Decorator:** `FiltroStrategy` (`modello_logico/filtrostrategy.h`) powers type, year, and criterion filters (`FiltroTipo`, `FiltroAnno`, `FiltroCriterio`), combined via `FiltroComposto`, negated with `FiltroNegato`, and constructed via `FiltroFactory`.
- **Observer (Qt Signals & Slots):** `Collezione` (`modello_logico/collezione.h`) inherits `QObject` and emits `mediaAdded`, `mediaRemoved`, `mediaUpdated`, `collectionCleared`, and `collectionLoaded` to update `MainWindow` without coupling the domain model to widgets.
- **Factory & Custom Iterator:** `MediaFactory`, `LibroFactory`, `FilmFactory`, and `ArticoloFactory` (`interfaccia/mediafactory.h`) centralize default and JSON object creation, while `Collezione::Iterator` iterates safely over the internal vector.

## Project structure

```text
PAO/
├── main.cpp                         # QApplication entry point, Fusion theme, QSS & icon loading
├── biblioteca.pro                   # qmake build configuration (C++17, Qt Core & Widgets)
├── resources.qrc                    # Embedded stylesheet and PNG icon resources
├── data.json                        # Sample multimedia collection dataset
├── Relazione.pdf                    # Academic technical report (Italian)
├── modello_logico/
│   ├── media.h / media.cpp          # Abstract base class & Template Method validation
│   ├── libro.h / libro.cpp          # Book entity & ISBN validation
│   ├── film.h / film.cpp            # Film entity & duration/rating helpers
│   ├── articolo.h / articolo.cpp    # Journal article entity & DOI validation
│   ├── collezione.h / collezione.cpp# Collection manager, QObject signals & custom Iterator
│   └── filtrostrategy.h / .cpp      # Strategy, Composite, Decorator & FiltroFactory
├── interfaccia/
│   ├── mainwindow.h / mainwindow*.cpp # Main window, filters, edit panel & validation logic
│   ├── mediacard.h / mediacard.cpp  # Card widget for individual media items
│   └── mediafactory.h / .cpp        # Factory helpers for UI/JSON instantiation
├── json/
│   └── jsonmanager.h / .cpp         # JSON schema validation, save/load & CSV export
├── styles/
│   └── styles.css                   # Qt stylesheet loaded via resources.qrc
└── immagini/                        # PNG toolbar and media-type icons
```

## Build and run

### Prerequisites
- **Qt 6** (`Core` and `Widgets` modules; tested with Qt 6 deprecation guards enabled in `biblioteca.pro`)
- A **C++17** compiler (`g++`, `clang++`, MSVC, or MinGW) and `qmake`

### Option 1: Qt Creator
1. Open `biblioteca.pro` in Qt Creator.
2. Select a configured **Qt 6 Desktop** kit.
3. Build and run (`BibliotecaManager`). Use **Open** in the app menu to load `data.json` as a sample collection.

### Option 2: Command line
```bash
git clone https://github.com/youngdord3/PAO.git
cd PAO
qmake biblioteca.pro   # or qmake6 biblioteca.pro depending on your OS
make                   # or mingw32-make / nmake on Windows
./BibliotecaManager    # or ./BibliotecaManager.exe on Windows
```

## Documentation

The full Italian design document covering class diagrams, design rationale, and testing notes is available in [`Relazione.pdf`](./Relazione.pdf).
