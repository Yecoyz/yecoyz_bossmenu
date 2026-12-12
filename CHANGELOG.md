# Changelog

## 1.0.9

- Removed the sand stripe above the boss menu sidebar and at the top of the monitor's idle screen.

## 1.0.8

- Works with yecoyz_multijob (`Config.Multijob`, used when that resource runs). The staff list also shows people who keep the job but work another one right now, marked "Second job". Promoting or firing them changes only that job, so they keep working the job they are in. Hiring checks the player's job limit and exclusive jobs first, with a clear message. Moving, creating and deleting ranks moves the ranks kept as second jobs along, and a rank someone keeps as a second job can't be deleted.

## 1.0.7

- Messages from the boss menu app on yecoyz_tablet (saved, errors, hired, fired, ...) are shown as notifications on the tablet itself instead of yecoyz_core notifications. At a computer or with the command nothing changes.

## 1.0.6

- An app for yecoyz_tablet (`Config.Tablet`): players with menu access get the boss menu as a **Company** app on their tablet, laid out like the other yecoyz tablet apps. The same access rules apply, the app comes and goes when a player's job, rank or access changes, and it only works while the tablet is out. Vehicles can't be spawned from it (use the garage mode or a computer).

## 1.0.5

- Rank numbers have no gaps anymore. Deleting a rank moves the ranks above it down, and creating a rank first closes any existing gap (0, 1, 2, 3, 7 becomes 0..4), then adds the new rank just below the boss rank, which becomes the highest. Employees and rank permissions move along. Needs yecoyz_core 1.5.1.

## 1.0.4

- Messages from the menu (saved, errors) are shown as yecoyz_core notifications instead of the menu's own toasts, so they look like every other notification and follow `Config.Notify` in yecoyz_core.

## 1.0.3

- Deposits and withdrawals have a cooldown per player (`Config.Economy.Cooldown`, 3 seconds by default, 0 turns it off).
- Players that join get the computer list through a callback instead of a request event.

## 1.0.2

- Qbox: you now get the keys of a vehicle bought in the menu. The keys are given on the server through yecoyz_core (qbx_vehiclekeys, wasabi_carlock, Renewed-Vehiclekeys, qb-vehiclekeys), and ox_fuel gets a full tank for everyone.
- Needs yecoyz_core 1.4.0.

## 1.0.1

- Better performance near a computer: the monitor screen is worked out once instead of every frame and is not drawn when it is off screen, and the check for small props on the desk skips everything that is not close to the monitor.
- The duty page loads shift history once instead of twice, and the activity log and item history read through the log index, so they stay fast as the log grows.

## 1.0.0

First release.

- Boss menu on an in-world computer: the camera moves in and the menu is used on the monitor, or over the whole screen.
- Staff: hire players near the computer, fire, promote, personal salaries and bonuses.
- Ranks: create, rename, reorder and delete ranks and change their salaries, for online and offline employees. New ranks go below the boss rank.
- Access for single employees and per rank, with rank rules.
- Work items bought with company money, straight into the buyer's inventory, with a list per job.
- Work vehicles bought with company money, into the job garage of zyke_garages, jg-advancedgarages, qb-garages, qbx_garages or esx_garage, or spawned at the computer.
- Company account: dashboard, deposits, withdrawals and history.
- yecoyz_duty statistics and shift management.
- In-game creator: pick a job and set up its computers and vehicle spawns, its vehicle and item shop (with your own pictures), the pages it can use and what each rank gets. Example shops for police, ambulance and mechanic are in `sql/presets.sql`. Monitors come with a keyboard and mouse, and small props in the way are hidden.
- Every feature can be turned off in the config.
- Needs yecoyz_core 1.3.0 or newer.
