---
layout: post
title: "Apache frente a Nginx"
author: "Nerea Jiménez"
categories: journal
tags: [apache,nginx]
---

Comparamos los dos servidores web más usados en Linux.

| Característica | Apache | Nginx |
|---|---|---|
| Modelo | Procesos / hilos (MPM) | Eventos, asíncrono |
| Configuración | `.htaccess` por carpeta | Centralizada |
| Contenido estático | Bueno | Muy eficiente |

