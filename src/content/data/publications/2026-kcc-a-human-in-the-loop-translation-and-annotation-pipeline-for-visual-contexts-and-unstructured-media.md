---
template: articles/publication
category: publication
status: published
date: 2026-06-26
title: 시각적 문맥과 비정형 매체 번역을 위한 HITL 기반 번역 및 어노테이션 파이프라인
slug: 2026-kcc-a-human-in-the-loop-translation-and-annotation-pipeline-for-visual-contexts-and-unstructured-media
summary: 비정형 시각 매체의 번역 품질과 작업 효율을 개선하기 위해 객체 상태 동기화 기반의 Human-in-the-Loop(HITL) 번역·검수 파이프라인을 제안하고 그 유효성을 실험적으로 검증하였다.
cover: publication.jpg
image: 2026-kcc-a-human-in-the-loop-translation-and-annotation-pipeline-for-visual-contexts-and-unstructured-media.jpg
year: 2026
authors: 정상민, 설진석
venue_type: Conference
venue_name: 한국정보과학회 2026 한국컴퓨터종합학술대회
venue_short: KCC
projects:
link: https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12929799
code: https://github.com/dev-danmuji/manga-translation-workbench
---

최근 AI 발전에도 불구하고, 만화 및 웹툰은 비정형 레이아웃과 시각적 문맥이 강하게 작용하여 상용 서비스만으로는 온전한 번역·검수를 수행하기 어렵다. 본 논문은 이를 보완하기 위해 비정형 객체 검출, OCR, UUID 기반 객체 상태 레코드, 구조화 중간 표현, 실시간 검수를 통합한 Human-in-the-Loop(HITL) 기반 번역 검수 파이프라인을 제안한다. 제안 시스템은 객체의 좌표, polygon, OCR 원문, 전사, 초벌·최종 번역문, 주석 및 상태값을 하나의 UUID에 매핑하고, 구조화 Markdown 편집 결과를 객체 상태에 역반영하여 검수 과정의 추적성을 유지한다. 또한 검수 결과를 Markdown, JSON, JSONL 및 HWPX로 연계한다. 파일럿 실험 결과, 비정형 객체의 Mask mAP50-95는 기준 모델 대비 11.69%p 향상되었고, 작업 시간은 수작업 대비 약 13% 단축되었다. 반면 LLM 초벌 번역은 생성 구간 유사도는 높았으나 번역 구간 누락 비율이 33.9%에 달해, 비정형 시각 매체 번역에서는 객체 상태 동기화와 HITL 검수가 필요함을 확인하였다.
