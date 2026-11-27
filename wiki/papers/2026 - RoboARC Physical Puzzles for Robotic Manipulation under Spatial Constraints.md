---
type: paper
status: draft
created: 2026-11-27
updated: 2026-11-27
tags: [paper, robotics, manipulation]
sources:
  - https://arxiv.org/abs/2611.33390
  - https://roboarc.embodied-first-exam.ai/
title: "RoboARC Physical Puzzles for Robotic Manipulation under Spatial Constraints"
year: 2026
venue: arXiv preprint
url: https://arxiv.org/abs/2611.33390
---
# RoboARC Physical Puzzles for Robotic Manipulation under Spatial Constraints

## TL;DR
공간 제약이 지배하는 조작 문제에서 Agent의 추론과 실제 센서 기반 기하 인식의 격차를 평가한다.
## Problem / Method
MuJoCo의 고정 장면 90개, 6개 제약 유형, 3종 로봇으로 구성한다. 물리 기반 성공 판정과 재생 가능한 기준 해법을 제공한다. Privileged는 전체 상태와 reset을 허용하고 Standard는 카메라 및 proprioception과 단일 시도를 사용한다.
## Results
- GPT-6 Astra/Codex: Privileged 86%, Standard 43%.
- VLA 4종의 zero-shot 단일팔 퍼즐 18개: 성공 없음.
- 선택된 15개 실패 퍼즐에서 자세 정보 +4%p, 부품 형상 +13%p, 둘 모두 +36%p (24→60%).
- Standard 실패 중 53%는 한 단계에서 정체.
## Limitations
두 regime은 관측과 재시도 조건이 동시에 달라 차이를 인식 오류만으로 설명할 수 없다. 15개는 선별된 부분집합이다. 논문 수치를 전체 EFE 웹 리더보드와 혼용하지 않는다.
## 적용 연구 (추론)
족장 클램프·파이프의 얽힘 해소를 단순 grasp success와 분리한다. CAD/점군 형상, 6D pose, 접촉 및 상대 운동 제약을 제공하고 분리 성공률, 재시도, 접촉력, 실행시간을 기록한다. 실제 센서 기반과 oracle 기반을 분리 평가한다.
## Open Questions
가림과 반사로 불완전한 형상이 들어올 때 성능은? 실제 중량물 및 마찰 조건에서 재현되는가?

## Connections
[[Object Singulation]] · [[Tangled-Prone Bin Picking]] · [[Vision-Language-Action Models]]
- [[2026-11-24 - RoboARC Source]]
## Evidence / Notes
공식 arXiv 초록 기준. 연구진 보고값이며 전문 및 PDF 주석은 미확인. 적용 제안은 Tier C 추론.
