---
title: "exprimiendo apple carplay"
layout: post
date: 2026-12-08
permalink: exprimiendo-apple-carplay
author: jartigag
image: /assets/images/posts/exprimiendo-carplay.png
tag:
  - apple
  - iphone
  - seat
  - coche
  - whatsapp
  - telegram
  - email
mastodonReplies: https://mastodon.social/@jartigag/117747532121678265
telegramReplies: https://t.me/jartigag_blog/121
---

Me he pasado a CarPlay. Lo mismo me da [Android Auto](exprimiendo-android-auto) que el de Apple. Todo tiene sus pros y contras.

Ambos suelen reducirse a un panel cómodo con el que poner el GPS y darle al *play* en una lista de canciones. Están pensados para no distraer al volante, por eso se limitan a unas pocas funciones básicas. Sin embargo, rascando un poco aparecen más posibilidades: desde volcar pensamientos a tu lista de pendientes sin dejar de conducir hasta escuchar algo fuera del servicio de streaming de música que acostumbres a usar.

## /índice:

* [Mensaje para luego](#mensaje-para-luego)
* [Guiado por el calendario](#guiado-por-el-calendario)
* [No sólo de Spotify oye uno](#no-sólo-de-spotify-oye-uno)
* [Bonus track: CarPlay sin ruedas](#bonus-track-carplay-sin-ruedas)

## Mensaje para luego

A mí me vienen muchas ideas a la cabeza mientras conduzco, o me acuerdo de tareas por hacer (¿será por tener el cerebro atento pero ocioso?). En su momento tiraba de [enviar para "leer luego"](exprimiendo-android-auto#one-last-thing) un WhatsApp a mí mismo. Quizá pueda montarlo mejor con Telegram o mi correo electrónico, aderezando todo a través de un bot, algún script o los [Atajos](https://apps.apple.com/app/id915249334).

De todas formas, creo que la implementación más limpia sería apoyándose en los [Recordatorios de iOS](https://apps.apple.com/app/id1108187841). Pedirle a Siri que anote lo que sea evita malabares entre aplicaciones y así se queda para cuando debas atenderlo. Me gustaría integrarlo con [mi lista en simple todo.txt](https://mastodon.social/@jartigag/tagged/todotxt), pero no he encontrado una manera sencilla y completa.

## Guiado por el calendario

Escribir direcciones en la pantalla del coche siempre es algo torpe, y ponerse a buscarlas en el móvil antes de arrancar requiere tomarse ese momento previo a conectarse con CarPlay o acordarse mientras vas al aparcamiento (siempre que no lleves nada en las manos). El asistente de voz te puede valer, si lo entiende a la primera. Pero hay una forma más directa de automatizar trayectos recurrentes (además del casa-trabajo que ya se sugiere) o citas esporádicas: tener a punto el calendario.

Si un evento tiene su dirección en el campo "ubicación", en el momento de salir hacia allá se muestra la ruta (con Google Maps, Waze, Apple Maps u OpenStreetMap) directamente.

## No sólo de Spotify oye uno

En el ecosistema de audio compatible con CarPlay hay vida más allá del catálogo musical de Spotify o de Apple Music:

- [Brave Playlist](https://brave.com/es/playlist/) permite cachear en el iPhone vídeos de YouTube u otra página con contenido multimedia y reproducirlos sin anuncios ni suscripciones.
- El [reproductor de audio de Telegram](https://telegram.org/blog/live-locations#new-media-player) se comporta como una biblioteca con los MP3 o grabaciones de tus canales y chats privados. Otra nube a tu disposición.
- Aunque para podcasts existan clientes dedicados, yo sí suelo ponérmelos en Spotify. Ahora que [han incluido audiolibros](https://www.spotify.com/audiobooks/), le estoy dando una oportunidad a este formato.
- [Desde hace no tanto, las notas de voz en WhatsApp](https://about.fb.com/news/2026/07/new-whatsapp-features-keep-up-with-the-way-you-actually-live/) (tanto las breves como las que podrían ser un podcast) se pueden escuchar desde el salpicadero.
- Es de esperar que apps tipo DAW como GarageBand no tengan interfaz en CarPlay, pero resulta que [Moises](https://apps.apple.com/app/id1515796612) sí aparece. Así que, muteando las pistas por separado, de camino al ensayo puedes entrenar tu oído, practicar entonación, analizar las voces...

## Bonus track: CarPlay sin ruedas

Si te pica la curiosidad técnica sobre cómo se comunica el iPhone con la unidad principal del vehículo (en mi caso, el sistema de Seat), merece la pena echar un vistazo a proyectos abiertos como [ChairPlay](https://github.com/NumberOneBot/ChairPlay). Investigar el protocolo permite entender qué ocurre por debajo de la interfaz y probar entornos de CarPlay directamente desde el escritorio sin tener que bajar al garaje con el portátil.
