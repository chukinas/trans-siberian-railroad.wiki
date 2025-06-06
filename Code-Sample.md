I spent several months at the end of 2024 developing a browser-based implementation of the game Trans-Siberian Railroad. Unfortunately, I was forced to put it aside in order to focus my energies on my job search. But even in its incomplete state, I think it does a good job of highlighting my developer skills and approach.

![image-20250605134304420](/home/jc/.config/Typora/typora-user-images/image-20250605134304420.png)

## tl;dr

* Frontend demo: [chukinas.com/](https://www.chukinas.com/)
* Code: [github.com/chukinas/trans-siberian-railroad](https://github.com/chukinas/trans-siberian-railroad)

## Background

First, let's give credit where credit is due. The original [Trans-Siberian Railroad](https://boardgamegeek.com/boardgame/180205/trans-siberian-railroad) is a board game designed by Tom Russell and published by Rio Grande Games. I own my own copy and highly recommend it as a middle-weight game.

I'm drawn to it because of its excellent gameplay. But also, I've been learning Russian for the past year. It's fun to have game components written in Cyrillic, to learn the correct pronunciation of the city names, and experience this historical period.

![Advertisement from Spielbox (Issue 1 - 2021)](https://cf.geekdo-images.com/WawDiVm-8eeXkqrGroPifw__imagepage/img/aZpmj5g859jPxOzZjggeXw9-KMI=/fit-in/900x600/filters:no_upscale():strip_icc()/pic6033200.jpg)

![Jugando primera partida](https://cf.geekdo-images.com/aEaE20FcQ-sjks2k_1hgrQ__imagepage/img/PU1udEbgKHw0hB-9pV7b0w1mX_Q=/fit-in/900x600/filters:no_upscale():strip_icc()/pic6937352.jpg)

Don't get the board game confused with the completely unrelated [TransSiberian Railway Simulator](https://store.steampowered.com/app/998400/TransSiberian_Railway_Simulator/) video game.

## App Overview

This is an Elixir/Phoenix/LiveView/Tailwind application hosted on [fly.io](https://fly.io/). There are two main sections of the code:

* The part that runs the frontend [chukinas.com/](https://www.chukinas.com/) demo. This is a relatively simple LiveView.
* The backend containing a large chunk of the game engine, plus a ton of unit tests.

These would ultimately be merged into one unified codebase one day.

## Frontend Demo

Let's dive into the [chukinas.com](https://www.chukinas.com/) demo. Looking at [`router.ex`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/tsr_web/router.ex), we can see that [`TsrWeb.GameLive`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/tsr_web/live/game_live.ex) is the responsible LiveView.  It creates a [`TsrWeb.GameState`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/tsr_web/game_state.ex) "view model" struct. Every half second, the LiveView ticks over and adds a new rail link to one of the six company colors. Simple enough.

## Backend

The backend is built around Event Sourcing, inspired largely by:

* [Greg Young](https://www.youtube.com/watch?v=8JKjvY4etTY&pp=ygUOZXZlbnQgc291cmNpbmc%3D) lectures

* [Practical Microservices: *Build Event-Driven Architectures with Event Sourcing and CQRS*](https://pragprog.com/titles/egmicro/practical-microservices/)  by Ethan Garofolo

I love this architecture:

* The source of truth is an append-only list of commands and events for each game
* I can ask questions of the events list like "Whose turn is it?", "How much money does player 2 have?", or "Which company built the Moscow-Kazan rail link?"
* It's very human-readable. I could print of the list of events, hand it to a non-programmer board gamer, and they could probably reproduce the current game state.
* No data goes to waste. Every state change is captured and saved.
* Time travel: It's very easy to figure out what the game state looked like at any given point in time.
* Debugging almost comes for free. Because the main data structure is a list of "things that have occurred", I don't have to do any print statements or tracing when a but happens. I just look at the list of events. "Oh strange, when player X placed an invalid bid, the code didn't produce the correct `bid_rejected` event. Lemme go fix that."
* Auditing also essentially comes for free. Your data is already very much in the shape you need.
* Testing is easy. I can build a list of events (current game state),  submit a command, and then check to see if I got the expected event(s) as a result. Not need for a database, so they are *super* fast. All this setup is easily collected into setups (see [example](https://github.com/chukinas/trans-siberian-railroad/blob/bcf418d69523162f93980a49ff98869cc2c9d012/test/tsr/interturn_1_dividends_test.exs#L4)).  Very easy to use a Given-When-Then organization in each test (see [example](https://github.com/chukinas/trans-siberian-railroad/blob/bcf418d69523162f93980a49ff98869cc2c9d012/test/tsr/interturn_1_dividends_test.exs#L15)).

Here's how this is applied in the app:

* All events and commands (collectively referred to as 'messages') are represented as generic structs ([`Tsr.Event`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/trans_siberian_railroad/event.ex), [`Tsr.Command`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/trans_siberian_railroad/command.ex)). 
* Each unique message (e.g. `start_auction_phase`)  is defined in [`Tsr.Messages`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/trans_siberian_railroad/messages.ex). 
* A game's top-level struct is the [`Tsr.Game`](https://github.com/chukinas/trans-siberian-railroad/blob/main/lib/trans_siberian_railroad/game.ex). You interact with it by queuing up a command  (via [`queue_command/2`](https://github.com/chukinas/trans-siberian-railroad/blob/bcf418d69523162f93980a49ff98869cc2c9d012/lib/trans_siberian_railroad/game.ex#L81)), then calling `execute/1`.  This recursively works through all commands, generating and storing all the needed events  and aggregations.