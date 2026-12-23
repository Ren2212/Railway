# Railway Reservation System

A collection of C and C++ console-based railway reservation system exercises. The repository contains two separate implementations of train and passenger reservation workflows, with train information, ticket booking, cancellation, passenger records, and administrative train management.

## Repository Contents

| File | Language / style | Overview |
| --- | --- | --- |
| `railway.cpp` | C-style program using Windows console APIs | Menu-driven reservation system with train management, ticket booking and cancellation, passenger records, and an admin menu. |
| `RAILWAY RESERVATION SYSTEM.cpp` | Legacy C++ / Turbo C++ style | Northern Railway-themed program with train listing, reservations, cancellations, waiting lists, reserved-ticket listings, and passenger information. |

These are separate programs with different implementations and data formats. They should be compiled and run independently.

## Features

### `railway.cpp`

The newer C-style implementation provides:

- **View train information** — displays train numbers, names, routes, fares, available seats, and times.
- **Book tickets** — records passenger details and decreases the available-seat count.
- **Cancel tickets** — searches passenger records using a phone number and removes a matching booking.
- **Admin access** — opens an administrative menu for passenger listings and train management.
- **Add trains** — records train details such as number, name, origin, destination, fare, seats, and departure time.
- **Delete trains** — removes a train by its train number.
- **File-based storage** — stores train and passenger data in local files.

The admin password is hard-coded in the source code. It is a demonstration mechanism, not secure authentication.

### `RAILWAY RESERVATION SYSTEM.cpp`

The legacy C++ implementation provides:

- Train listing and train lookup.
- Passenger ticket reservations for a limited set of upcoming dates.
- Route selection for the available train services.
- Seat availability checks and waiting-list registration.
- Ticket cancellation.
- Waiting-list and reserved-list displays.
- Passenger and ticket information lookup.
- Binary-file storage for train and ticket records.

The program initializes a sample list of trains, including Rajdhani Express, Taj Express, Gomti Express, Kalka Mail, and Kalindi Express.

## Technology

- C / C++
- Console-based user interfaces
- Standard input/output and file handling
- Windows-specific console functions in `railway.cpp`
- Legacy Borland/Turbo C++ headers and functions in `RAILWAY RESERVATION SYSTEM.cpp`

## Getting Started

### Requirements

For `railway.cpp`:

- Windows
- A C compiler such as MinGW-w64 GCC
- A Windows console

For `RAILWAY RESERVATION SYSTEM.cpp`:

- A compatible legacy Borland/Turbo C++ environment, or source-code modernization before compiling with a current compiler.

> **Compatibility note:** The legacy file uses headers and functions such as `fstream.h`, `conio.h`, `dos.h`, `getdate()`, `gotoxy()`, and `textcolor()`. These are not part of modern standard C++. It will not compile unchanged with a typical modern GCC or Clang toolchain.

## Build and Run: `railway.cpp`

Clone the repository:

```bash
git clone https://github.com/Ren2212/Railway.git
cd Railway
```

On Windows with MinGW-w64 installed, compile:

```bash
g++ -std=c++11 -Wall -Wextra railway.cpp -o railway.exe
```

Run from a writable working directory:

```powershell
.\railway.exe
```

The program uses Windows console commands such as `cls` and `COLOR`, and uses `conio.h` functions such as `getch()`. A Windows-compatible compiler/runtime is therefore required for the existing implementation.

### Data files

The program reads and writes these files in its current working directory:

- `train_details.txt` — serialized train records.
- `train_report.txt` — stored train count.
- `booklist.txt` — serialized passenger booking records.
- `booklistreport.txt` — stored booking count.

The files are written using binary `fread` / `fwrite` operations despite their `.txt` extensions. Keep the files together and run the program from the directory where you want its data stored. Back them up before experimenting with the program.

## Running the Legacy C++ Program

The file `RAILWAY RESERVATION SYSTEM.cpp` is intended for a Turbo C++-style environment. Open it in a compatible legacy IDE/compiler and build it there.

For use with a modern compiler, it needs a modernization pass. Typical changes include:

- Replace obsolete headers such as `fstream.h` with standard C++ headers.
- Replace DOS/Turbo-specific screen and keyboard functions with portable alternatives.
- Replace the legacy date API with standard date/time facilities.
- Update old file I/O and input handling.
- Review binary record persistence and validation.

## Important Limitations

These programs are educational console applications, not production reservation platforms.

- **No real railway integration:** train schedules, fares, and routes are local sample data; there is no connection to a railway operator or live booking service.
- **Local file persistence:** records are stored in local files rather than a database or transactional service.
- **Security:** the admin password in `railway.cpp` is hard-coded. It should not be used to protect real data.
- **Input safety:** fixed-size character arrays and unbounded `scanf` string input can cause buffer overflows. Input validation needs substantial improvement.
- **Booking consistency:** seat counts and booking records are updated separately, and cancellation does not robustly restore the associated train's available seat count.
- **Cancellation matching:** the current cancellation workflow searches by phone number, which may be ambiguous if a passenger has multiple bookings.
- **Error handling:** file-open and read/write failures are not consistently checked before file operations.
- **Legacy implementation:** the Turbo C++ version relies on obsolete compiler-specific APIs and should be treated as historical coursework code until modernized.

Do not use either implementation for real ticket sales, passenger-data management, or operational railway services without redesign, testing, secure storage, and appropriate authorization.

## Possible Improvements

- Modernize both programs to standard C++ and remove platform-specific console dependencies.
- Replace fixed-size character arrays with safer standard library types.
- Add structured input validation and robust error handling.
- Store trains, passengers, and reservations in a relational database.
- Make booking and cancellation operations transactional so seat availability remains consistent.
- Generate unique booking references and support cancellation by booking ID.
- Add secure authentication and role-based administrative access.
- Add automated tests for booking, cancellation, waiting-list, and train-management workflows.
- Separate business logic, persistence, and user-interface code.

## License

No license is currently specified in the repository. Unless a license is added, the project remains subject to the applicable default copyright rules.
