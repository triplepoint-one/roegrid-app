<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/banner.png">
    <img src="docs/media/banner.gif" alt="RoeGrid. Three computers bid for the job. The fastest one wins." width="100%">
  </picture>
</p>

I used to start every simulation by hand, on one machine. Now a laptop, a workstation and a cluster share one queue, and it has run about a thousand jobs so far. I mostly watch.

It works through a standalone desktop interface, along with your favourite AI companions.

I'm a Mac person, so it's made for the Mac first. It also lives on Linux and on Windows, and one computer is enough.

| Can I have it? | Made for | Tested |
|---|---|---|
| Not yet. This page shows what it does. There's nothing to download, and the source stays with me | A Mac first, with macOS 13 or newer. Also Linux, and Windows with WSL 2. More computers of any of these can join in | On one Mac, one Windows PC and two Linux computers. Nobody else's yet |

Here's a demonstration of its salient features, in 2 minutes 44 and without a sound. Press play:

https://github.com/user-attachments/assets/ed2df1b3-42cf-4309-9a5f-3942f5e0cf0c

<p align="center">
  <img src="docs/media/01-three-bids.gif" alt="Three made-up computers in the RoeGrid dashboard. A job lands on the cluster, two more on the laptop and the workstation, then the job's panel shows the three bids" width="880">
</p>
<p align="center"><em>The cluster says 3 minutes, the laptop 16, the workstation 20. Sold.</em></p>

## What it does

**It guesses how long a job will take on each machine,** and learns from every one it finishes. The bid counts the queue, the copying and the run, so a fast computer with a long line can lose to a slower one with nothing to do.

**When a colleague needs the cluster, a job freezes mid-calculation,** then carries on from the same spot once there's room.

**Small jobs slip into the gaps** while the big ones wait their turn. The big one still starts when it would have.

| | |
|---|---|
| ![A running job in the dashboard turns to paused when somebody else fills the cluster, then continues at the same percentage](docs/media/02-freeze.gif) | ![The queue in the dashboard: one large job waits, two small jobs start before it on free cores](docs/media/03-gaps.gif) |
| A colleague needs the cluster. The job holds its breath. | Small jobs find the gaps. |

**Watch the countdown in the iPhone's Dynamic Island,** then pause, stop or reshuffle the queue from wherever you are. To pair the two, scan a code on the computer's screen and type six digits. If a phone gets lost, you cut off only that one. The app also tells you when a job has failed or a long one is done, even with the app closed. That part takes Apple's paid developer account.

**The Apple Watch has one dot.** Red means keep the Mac on, green means you may close the lid.

**It notices when there's a game running on the workstation** and keeps out of its way.

**After a power cut,** the job puts itself back in the queue.

**When the line drops or a disk is full,** it goes on where it was and tries again for as long as it takes. A job still runs only once. When it can't help itself, it tells you on the dashboard, on your screen and on the iPhone.

**One setup for a Mac, Linux and Windows.** It looks at the computer, asks up to six questions, and shows what it would install before it does anything.

| | |
|---|---|
| ![The countdown of a running job in the iPhone's Dynamic Island and on the lock screen](docs/media/04-dynamic-island.gif) | ![The workstation is full with a game, so a render starts on the laptop, and the job's panel gives the reason](docs/media/05-game.gif) |
| Two minutes left. You can have a coffee. | The workstation is busy with dragons. The render goes to the laptop. |

The jobs in the pictures belong to Kettle, a made-up rocket engine that runs on boiling water. 0.88 newtons of thrust. An apple weighs about one.

## The numbers

| What | Value | How it was measured |
|---|---|---|
| Jobs so far | 1,022 finished, 115 failed, 198 cancelled | Its history on three machines, 13 to 23 December 2026 |
| Guesses for a kind of job it has seen twice | Half of the jobs took between 0.75 and 1.12 times the guess | 189 jobs of a minute or longer, same days |
| 32 stress analyses, one after the other on the laptop | 22 minutes | 41.4 s for one, times 32. CalculiX with 8 threads on a MacBook Pro with M5 Pro, 3 December 2026 |
| The same 32, all at once on the cluster | 92 seconds | CalculiX, 8 cores each, on a Linux server with 256 cores, 13 December 2026 |
| Jobs finished while the scheduler was killed 188 times | 2,800, and none ran twice | Bench only: pretend computers, cut off at random for 105 minutes. Every result was right, byte by byte. Version 1.5.22, 25 December 2026 |
| What the scheduler costs your Mac | 27 MB of memory and 1% of one core | 90 minutes with three machines and running jobs, same MacBook Pro, 23 December 2026 |

## Tested on

| Device | System | What ran there |
|---|---|---|
| MacBook Pro with M5 Pro | macOS 27.3 | The scheduler, the dashboard, and jobs |
| Windows PC | Windows 11 with WSL 2 | Jobs, and the setup |
| Linux server with 256 cores | Linux | Jobs |
| Small Linux computer with 4 cores | Ubuntu 24.04 | The setup, and jobs |
| iPhone Air | iOS 27.2.1 | Pairing, progress, the countdown, buttons and messages |
| Apple Watch Ultra 3 | watchOS 27.2.1 | The dot, and messages |
| Samsung Galaxy Z Fold8 | Android 17, One UI 9 | Pairing, the jobs, the widget and buttons |

## What it can't do

1. It writes no solvers. It runs yours: OpenFOAM, CalculiX, PyFR, Blender, CONVERGE, or any script. It can fetch CalculiX for you, and OpenFOAM on Linux and Windows.
2. The scheduler needs a computer that is awake. Jobs that already run carry on without it, new ones wait.
3. The first guess about a new kind of job can be badly wrong. It starts at ten minutes and gets better from there.
4. It's a queue for one person. There are no accounts, and everybody who can use your account on that computer can use the queue.
5. The phone and watch apps aren't in any store. There's one for Android by now, and it has met exactly one real phone.
6. Not tested yet: any computer that isn't mine. The game has only been a pretend one, and PyFR has only had one small case to solve.

## What leaves your computer

Your cases travel over SSH to the computers you added, and to nobody else. There is no account, no analytics and no update check. Two parts are optional: the phone apps read a small summary of the queue through a relay in your Cloudflare account, and an AI companion sees what it asks for, such as job names and log lines. If you switch on messages for a phone, Apple or Google learns that a job has ended and whether it failed, but not which one.

## How it's made

The scheduler is plain Python with nothing to install, the dashboard is one HTML file, and small helper scripts travel to the other computers over SSH. The Mac, iPhone and watch apps are written in Swift, and the Android app in Kotlin.

Made by Rohan Vimal at [Triple Point](https://triplepoint.one). The code was developed with Claude. The queue still beats us both at remembering which machine is free.

## Thanks

RoeGrid only decides who works next. The work is done by other people's software, and some of the best ideas are theirs too.

| Who | What for |
|---|---|
| Guido Dhondt ([@Dhondtguido](https://github.com/Dhondtguido)) and Klaus Wittig | [CalculiX](https://github.com/Dhondtguido/CalculiX), for stress |
| Freddie Witherden ([@FreddieWitherden](https://github.com/FreddieWitherden)), Peter Vincent and the PyFR team | [PyFR](https://github.com/PyFR/PyFR), for flow on a graphics card |
| [OpenCFD](https://www.openfoam.com) and everyone who works on OpenFOAM | Flow cases |
| The [Blender](https://www.blender.org) community | Renders |
| [Convergent Science](https://convergecfd.com) | CONVERGE, for combustion |
| Richard Hipp and the [SQLite](https://sqlite.org) developers | The one file that holds the queue and its history |
| The OpenBSD project | [OpenSSH](https://www.openssh.org), the road every job travels on, and [LibreSSL](https://www.libressl.org), which checks every tap from the phone |
| Daniel Stenberg ([@bagder](https://github.com/bagder)) and everyone who works on curl | [curl](https://curl.se), which asks Apple to wake the iPhone |
| Kristaps Dzonsons ([@kristapsdz](https://github.com/kristapsdz)) | openrsync, which copies the cases on a Mac |
| Andrew Tridgell, Paul Mackerras, Wayne Davison and Zen Dodd ([@steadytao](https://github.com/steadytao)) | [rsync](https://github.com/RsyncProject/rsync), which copies them everywhere else |
| Wolf Vollprecht ([@wolfv](https://github.com/wolfv)) and the [mamba team](https://github.com/mamba-org) | micromamba, for jobs that bring their Python along |
| Yonas Kolb ([@yonaskolb](https://github.com/yonaskolb)) | [XcodeGen](https://github.com/yonaskolb/XcodeGen), which sets up the project of the phone apps |
| [Apple](https://developer.apple.com) | SwiftUI, which draws the apps, and the Dynamic Island a running job sits in |
| Google's [Android](https://developer.android.com/compose) team, [JetBrains](https://github.com/JetBrains/kotlin), Sean Owen ([@srowen](https://github.com/srowen)) and Jesse Wilson ([@swankjesse](https://github.com/swankjesse)) | Jetpack Compose, Kotlin, ZXing and OkHttp, which the Android app is made with |
| [Cloudflare](https://github.com/cloudflare/workers-sdk) | Wrangler, which puts the relay for the phone in place |
| Arne Beer ([@Nukesor](https://github.com/Nukesor)) and the people behind HEFT, Dask, Slurm, Flux, HTCondor, BOINC and Kueue | The ideas |
| The [Python](https://www.python.org) community | Everything here is written in it |
| Alfredo Marco Pradil ([@marcologous](https://github.com/marcologous)) | [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk), the lettering in the pictures |
| The people behind the [Model Context Protocol](https://modelcontextprotocol.io) | The common language between the tool and your companion |

## Small print

Made by Triple Point. Not affiliated with, endorsed by or sponsored by the companies named here. The names and logos of the Roe tools and Triple Point belong to Triple Point.

Apple, Dynamic Island, iPhone, Mac and macOS are trademarks of Apple Inc., registered in the U.S. and other countries and regions. CONVERGE and CONVERGE Studio are trademarks of Convergent Science. Claude is a trademark of Anthropic, PBC. Windows is a trademark of the Microsoft group of companies. Android is a trademark of Google LLC. This offering is not approved or endorsed by OpenCFD Limited, producer and distributor of the OpenFOAM software via www.openfoam.com, and owner of the OPENFOAM® and OpenCFD® trade marks. All other names belong to their owners.

All rights reserved, see the [licence](LICENSE).
