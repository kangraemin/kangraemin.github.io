# Ram's 개발 블로그

안드로이드 개발자가 코틀린, 코루틴, JVM과 AI 에이전트 자동화를 공부하고 직접 만들며 겪은 것을 정리하는 블로그예요. 이 저장소에는 글 원고와 사이트 설정이 함께 있습니다.

**블로그 읽기: https://kangraemin.github.io**

## 어떤 글이 있나

2020년부터 쓴 글 91편이 있어요. 안드로이드가 46편으로 가장 많고, 운영체제 13편, Django 12편이 뒤를 잇습니다.

- [코루틴 동작 원리 (Continuation, CPS, State Machine)](https://kangraemin.github.io/android/2025/04/23/coroutine-continuation/)
- [Kotlin - Channel](https://kangraemin.github.io/android/2025/04/15/flow-channel/)
- [운영체제 스터디: 가상 메모리 관리](https://kangraemin.github.io/operation%20system/2021/03/10/virtual-memory-management/)
- [Claude Code가 AI에게 보내는 프롬프트를 직접 뜯어봤다](https://kangraemin.github.io/android/2026/03/18/claude-inspector/)
- [글쓰기 공모전 마감 모음 사이트를 맥 한 대로 만들고 운영하기](https://kangraemin.github.io/project/2026/10/19/writing-contest-site/)

[카테고리](https://kangraemin.github.io/categories/), [태그](https://kangraemin.github.io/tags/), [전체 목록](https://kangraemin.github.io/archives/)에서 찾거나 [피드](https://kangraemin.github.io/atom.xml)로 구독할 수 있어요.

## 어떻게 만들었나

글을 Markdown 파일로 쓰면 Jekyll(글 파일을 웹페이지로 바꿔 주는 도구)이 사이트를 만들고, GitHub Pages에서 보여 줍니다. 테마는 [NexT](https://github.com/simpleyyt/jekyll-theme-next)의 Muse예요.

테마에 더해, 검색엔진과 AI가 글을 읽기 쉽게 하는 정보도 사이트를 만들 때 자동으로 넣어요.

- [`llms.txt`](llms.txt): AI 도구가 읽는 글 목록이에요. 카테고리별로 제목, 주소, 날짜를 적습니다.
- [`jsonld.html`](_includes/_partials/head/jsonld.html): 글마다 제목, 작성일, 작성자를 검색엔진용 구조화 데이터(JSON-LD)로 넣습니다.

## 내 컴퓨터에서 띄우기

Ruby와 Bundler가 필요해요.

```bash
bundle install
bundle exec jekyll serve
```

새 글은 `_posts/`에 `2025-04-15-flow-channel.md`처럼 날짜로 시작하는 이름으로 넣고, 맨 위에 제목과 분류를 적어요. `<!-- more -->` 앞부분은 요약으로 쓰입니다.

```yaml
---
title: Kotlin - Channel
date: 2025-04-15
categories:
 - Android
tags:
 - Kotlin
 - Coroutine
---
```

## 폴더

| 위치 | 내용 |
| --- | --- |
| [`_posts/`](_posts) | 글 원고 |
| [`_config.yml`](_config.yml) | 사이트 이름, 메뉴, 테마, 플러그인 설정 |
| [`_layouts/`](_layouts), [`_includes/`](_includes) | 화면 틀과 부품 |
| [`_sass/`](_sass), [`assets/`](assets) | 스타일, 스크립트, 그림 |
| [`about/`](about) | 소개 페이지 |
