# Arda Aycan

I build software that talks directly to hardware. To figure out how my laptop
controlled its keyboard lighting, I lit one key at a time and compared the USB
traffic. That experiment became BetterRGB, a Windows application I wrote in C.

I'm a software engineering student at 42, currently working on
[ft_transcendence](https://github.com/EpicYamo/ft_transcendence), the final
project of the common core. Outside the curriculum, I work on device protocols,
embedded systems and radio-controlled aircraft.

## Featured projects

**[BetterRGB](https://github.com/EpicYamo/BetterRGB)** — I wrote Python tools
to decode USB captures, mapped the keyboard's physical keys to bytes in HID
reports, and built per-key RGB controls for Tongfang laptops with ITE8291
controllers.

**[Ophis](https://github.com/EpicYamo/ophis)** — I reverse-engineered the
Razer Blade 14's control protocol and verified each command on a real laptop.
My Python app controls fan curves, performance modes, lighting and battery
charge limits on Linux and Windows.

**[NanoLink](https://github.com/EpicYamo/NanoLink)** — I built a radio control
and telemetry system for fixed-wing aircraft. An Arduino Nano transmitter sends
commands over nRF24, while two STM32 boards carry sensor and GPS data from
the aircraft to a desktop monitor.

**[Veyrwren-78](https://github.com/EpicYamo/Veyrwren-78)** — I'm developing a
780 mm 3D-printable FPV flying wing with interchangeable camera mounts.
I used the printable geometry to compare wing flex with and without carbon
reinforcement, and published the Blender model, simulation code and build guide.

**[PrismRT](https://github.com/EpicYamo/PrismRT)** — I turned a 42 ray tracing
exercise into an interactive 3D editor in C. You can move objects, edit
materials and undo changes in real time, then render the scene on the CPU
with Phong lighting, bump mapping and antialiasing.

**[ft_irc](https://github.com/EpicYamo/ft_irc)** — A C++98 IRC server that
keeps clients responsive even when one connection stalls. A single `poll()`
loop handles non-blocking sockets, channel commands, private messages and
file-transfer relays.

**[minishell](https://github.com/EpicYamo/minishell)** — A Unix shell in C
that takes a command from the prompt through tokenisation, parsing and
execution. It handles pipelines, redirections, heredocs and signals across
child processes.

**[Lonca](https://github.com/EpicYamo/lonca)** — At the KÖK&KOD Hackathon,
my team built a platform that turns verified heritage records into interactive
mini-apps. An AI agent generates code with our SDK, and the server checks
types and platform rules before showing a live preview.

## Toolbox

C · C++ · Python · JavaScript · Shell · Linux · POSIX (sockets, signals,
threads, processes) · Embedded (STM32 · nRF24) · Docker · MiniLibX · ncurses ·
Git

## Contact

- Email: [epicyamo@gmail.com](mailto:epicyamo@gmail.com)
