---
title: "{{ replace (replaceRE `^\d{4}-\d{2}-\d{2}-` `` .File.ContentBaseName) `-` ` ` | title }}"
author: Jonas De Maere
description:
tags: [wine]
categories: [wine]
---
