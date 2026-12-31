# AndoWuber

An open fork of [Wuber](https://github.com/WuberAddon/wuber), the World of Warcraft (WoW Forever) addon for booking Warlock summons and Mage food and water. Its author, Anita Lift, ended development with version 4.2.0 on 31 December 2026 and left the code under the GPL for anyone to carry on.

**The point of this fork: no driver is special.** No code, payment, name or mark moves a driver up a list or makes them stand out.

> Status: 0.2, **not yet tested in the game**. Every file compiles, but the test suite has not been run on these changes. The inherited tests for VIG, founder marks and the lowest fares check things that no longer exist here and are expected to fail until they are updated.

## What was removed

| In Wuber | Here |
|---|---|
| VIG: a signed code tied to one character. In 2.8.1 to 2.9.33 it also affected the order in which drivers were offered (how much varied by version). Since 3.0.0 it was only a gold look. | Gone: the codes, the signature check, `/wuber vig`, the network messages and everything that switched the gold look on. |
| Four founder characters by name: built into every copy as contacts for new riders, trusted alone about new versions, their names protected, tie-breaks in the lists. | The list is empty and the tie-breaks are gone. |

You can check the old behaviour yourself: [`W.VigStanding` in 2.9.33](https://github.com/WuberAddon/wuber/blob/v2.9.33/Wuber/Net/Beacons.lua#L1222). Everything this fork changed: [compare with 4.2.0](https://github.com/WuberAddon/wuber/compare/v4.2.0...girthquake-io:AndoWuber:main).

Some drawing code for the gold look is still in the UI files. Nothing sets it off any more.

## How drivers are ordered

The code is in `Wuber/Net/DriverList.lua` and `Wuber/Net/Beacons.lua`. For a booking:

1. Open before busy before paused, and drivers you heard from directly before ones you only heard about.
2. Drivers who recently let you down go after the others.
3. A guild ride on the house, then WUBER HOUR (a reduced fare any driver can offer).
4. The lowest fare, counting riders already waiting. The cheapest goes first even if the difference is one copper. A price cut counts for the order 10 minutes after it is made; riders pay the lower fare at once.
5. Ties are broken by a number worked out from the names, different for each rider.

Your own favourites are asked first.

Still in there, so you know: a starter list of 30 driver names (`W.SEEDS` in `Wuber/Core/Base.lua`), inherited from Wuber. A new rider who knows nobody asks them who is online. It does not change their place in a list.

## No minimum fare (0.2)

- **Any price.** Wuber stops drivers from charging under 1g, hides drivers who ask less, and ignores fares under 50s. Here a driver can charge anything from 1 copper.
- **No close-fare rule.** Wuber treats fares near the cheapest as equal when it picks a driver: next to a 1g driver, one asking 1g 50s has the same chance. Here the cheaper one goes first.

Riders on Wuber 3.0.1 or later still don't see drivers under 1g. Fares under 50s are also left out of the driver tables that players pass to each other, because Wuber's clients can't read them there: AndoWuber riders see those drivers when they hear from them directly.

## Works with Wuber

It speaks the same network protocol, so riders and drivers on Wuber and AndoWuber should see each other. That is why it still says 4.2.0 to other players and inside its own window. The fork's own number is in `VERSION`.

People still on Wuber 2.8.1 to 2.9.33 see the order their own copy works out; this fork cannot change that.

## Install

Copy the `Wuber` folder into `Interface\AddOns`, replacing the original. The folder keeps its name so your settings carry over, and so the two can't run at once. Addon managers may offer to replace it with the original: set it to ignored there.

## Licence and credit

Code: GNU GPL, version 3 only, as Wuber's (see `LICENSE`). Wuber is Copyright (c) 2026 Anita Lift. Textures, sounds, fonts and other third-party parts keep their own terms: see `NOTICE` and `docs/THIRD-PARTY.md`. Changes in this fork date from 31 December 2026 on and are in the git history.

This fork is not made or endorsed by Anita Lift or Blizzard Entertainment. The original README is [here](docs/README-wuber-4.2.0.md).
