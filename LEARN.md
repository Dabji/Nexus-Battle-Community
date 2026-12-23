# 🎓 Aprende con Community / Learn with Community

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Community** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo dar voz a los jugadores sin perder el control de lo que se publica?

## Paso 1: Encontrar los límites del agregado

Un hilo admite 500 mensajes. Como la regla es del hilo, los mensajes viven dentro de él.

> **Aprendizaje clave:** las reglas señalan qué datos deben ir juntos.

## Paso 2: Separar señal y decisión

El filtro solo marca. Un falso positivo cuesta una revisión, no un comentario borrado.

> **Aprendizaje clave:** automatiza la detección y deja el castigo a las personas.

## Paso 3: Probar como lo haría un visitante

Cada pieza funcionaba y el resultado era incorrecto. Bastó abrir la lista pública sin sesión para verlo.

> **Aprendizaje clave:** prueba el efecto que ve el usuario, no solo el cambio en la base.

## 🧪 Ejercicios

1. Crea un comentario desde `/api/docs`, repórtalo, ocúltalo y comprueba la lista pública.
2. Añade un patrón al filtro y una prueba que lo demuestre.
3. Discute cuándo conviene eliminar y cuándo ocultar.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Community** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you give players a voice without losing control of what is published?

## Step 1: Find the aggregate boundary

A thread allows 500 messages. Since the rule belongs to the thread, messages live inside it.

> **Key takeaway:** rules point to the data that must stay together.

## Step 2: Separate signal from decision

The filter only flags. A false positive costs a review, not a deleted comment.

> **Key takeaway:** automate detection and leave punishment to people.

## Step 3: Test like a visitor

Every piece worked and the result was wrong. Opening the public list signed out was enough to see it.

> **Key takeaway:** test the effect the user sees, not just the change in the database.

## 🧪 Exercises

1. Create a comment from `/api/docs`, report it, hide it and check the public list.
2. Add a pattern to the filter and a test that proves it works.
3. Discuss when to delete and when to hide.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
