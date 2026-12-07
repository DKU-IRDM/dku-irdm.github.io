---
template: articles/publication
category: publication
status: published
date: 2026-06-25
title: 잠재 분포 정렬을 통한 파라메트릭 RAG의 노이즈 필터링 기법
slug: 2026-kcc-latent-distribution-alignment-for-noise-filtering-in-parametric-rag
summary: 파라메트릭 RAG의 검색 오류에 대한 강건성을 향상하기 위해 노이즈 LoRA를 병합 이전에 식별·제거하는 분포 정렬 기반 필터링 기법을 제안하였다.
cover: publication.jpg
image:
year: 2026
authors: 윤왕규, 설진석
venue_type: Conference
venue_name: 한국정보과학회 2026 한국컴퓨터종합학술대회
venue_short: KCC
projects:
link: https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12929844
---

검색 증강 생성(RAG) 기법은 근래 대형 언어 모델(LLM) 활용 기법으로 널리 사용되고 있으나, 컨텍스트 길이의 한계로 인해 주입할 수 있는 정보에 한계가 있다. 이를 극복하기 위한 한가지 방법으로, 증강할 문서를 LoRA의 형태로 파라미터 내재화하여 추론을 하는 파라메트릭 RAG 기법이 제안되었다. 그러나 파라메트릭 RAG는 문서에 대응되는 LoRA가 잘못 검색 되었을 경우, 그에 대한 강건성이 부족한 측면이 있다. 본 논문에서는 질의와 무관하게 잘못 검색된 노이즈 LoRA를 병합 이전 단계에서 식별하여, 파라미터 공간의 오염을 사전에 차단하는 분포 정렬 기반 필터링 기법을 제안한다.
