---
title: "EPortfolio Post 6: Tryall - Loadout Menu, "
description: ""
date: 2026-11-22T21:22:07-08:00
image: 
math: 
toc: true
license: false
hidden: false
comments: true
keywords: []
draft: true
---

# Background

In the last sprint, I worked on adding the behavior of certain statuses the player can inflict on enemies. Unlike the slow effect, which applied a one time debuff to an enemy's movement and attack speed, these other statuses had recurring effects such as dealing damage over time or accumulating stacked effects. It was a bit of a slower sprint for me, though some of that effort was spent merging a fair amount of features from teammates and resolving the conflicts of each.

This sprint, I got more efficient with keeping up with these merges and conflict resolutions. I was able to get some large features in so they'll be ready for our final sprint. In our project, we've had a lot of features not available to the player because there was no method of exposing them. We have 9 different skills in our project and 6 different enemies available, but have been limited to displaying 4 skills at a time and stuck with two enemies. My goal was to make a way to expose these features to appreciate the work of my groupmates. Starting with a menu to change the player's skill loadout between all of the skills they own. I've also reimplemented the wave system in a way where the Unreal Editor no longer crashes.

# Loadout Menu


{{<video
    src="/blog/CAGD470/Loadout.webm"
>}}