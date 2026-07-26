# Multiplayer and Dedicated Servers

Critical Path works in multiplayer, including dedicated servers. **The analysis is performed by the host.**

## Why the panel refuses on a joined client

If you join someone else's game and open the panel, you will see:

> **Production data is not available on this client**
> Machine contents, storage levels and vehicle stations are tracked by the server, so Critical Path cannot measure this factory from a joined game. Open the panel on the host to get an accurate report.

![The panel on a joined client](CriticalPath-MultiplayerClient.png)

This is deliberate, and it is not a bug.

Machine inventories, storage levels, station contents and fluid buffers are all server-side. A joined client can see buildings but reads empty or stale values for their contents. An analysis built from that data would solve perfectly cleanly and be confidently wrong — it would report a working factory as starved, because from the client's point of view every machine looks empty.

A wrong report is worse than no report, because you would act on it. So the panel says what it cannot see instead of guessing.

## What to do instead

Open the panel on the **host** — the machine running the save, or the dedicated server's own view. The report there is complete and accurate.

## Dedicated servers

Critical Path runs on dedicated servers and analyses the world correctly there. Install it on the server as well as on clients, and keep the versions matched.

## Performance

Analysis happens off the game thread. Opening or refreshing the panel costs a brief moment on the game thread to read the world — on a very large factory, roughly a tenth of a second — and the solving happens in the background. Nothing re-runs on a timer; a report is only produced when you ask for one.
