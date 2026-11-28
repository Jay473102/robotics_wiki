---
type: paper
status: draft
created: 2026-11-27
updated: 2026-11-27
tags: [paper, robotics, manipulation]
sources:
  - https://arxiv.org/abs/2611.33380
  - https://github.com/leggedrobotics/foci
title: "FOCI Trajectory Optimization on Gaussian Splats for Gaussian Robots"
year: 2026
venue: arXiv preprint
url: https://arxiv.org/abs/2611.33380
---
# FOCI Trajectory Optimization on Gaussian Splats for Gaussian Robots

## TL;DR
로봇과 환경을 Gaussian 집합으로 표현하고 두 필드의 중첩 적분으로 미분 가능한 충돌 비용을 구성한다. 좁은 공간에서 로봇 방향까지 고려한 궤적 최적화가 목적이다.
## Problem / Method
기존 보수적 bounding volume은 실제 통과 가능한 공간을 배제할 수 있다. 로봇 Gaussian을 관절 기구학과 함께 이동시키고 환경 Gaussian과의 중첩을 궤적 비용으로 사용한다.
## Mathematical intuition (추론)
정규화 Gaussian 두 개의 곱 적분은 평균 차이를 입력으로 하고 공분산 합을 공분산으로 하는 Gaussian 밀도와 같다. 따라서 방향과 크기에 따라 중첩 비용이 달라지며 pose에 대한 미분이 가능하다. 실제 논문의 가중치 및 비용 정의는 원문 확인 필요.
## Evaluation
저자는 고정/이동 베이스 매니퓰레이터, 보행 로봇, UAV와 정적·동적 환경을 다루며 수십만 Gaussian 장면에서 수초 수준의 계획을 보고한다. 세부 표와 하드웨어 조건은 전문 확인 필요.
## Limitations
3DGS는 시각 재구성 표현이지 점유 공간의 보수적 보증이 아니다. 중첩 비용은 인증된 충돌 회피나 접촉력 모델을 대신하지 않는다.
## 적용 연구 (추론)
UR7e 주변 혼재 파이프의 접근·인출 경로 후보 최적화에 활용한다. CAD/mesh 기반 충돌검사와 비교하고 최소 clearance, 계획시간, 실제 충돌률, 가려진 영역의 불확실성을 평가한다. 의도적 접촉·얽힘 해소는 별도 물리 계획 계층에서 처리한다.
## Open Questions
반사 금속에서 3DGS 형상 신뢰성은? 가려진 부재와 로봇 자체 충돌을 어떻게 보수적으로 검증할 것인가?

## Connections
[[Signed Distance Field Collision Detection]] · [[Neural Implicit Surface Representation]] · [[Tangled-Prone Bin Picking]]
- [[2026-11-24 - FOCI Source]]
## Evidence / Notes
공식 arXiv 초록 기준. 연구진 보고값이며 전문 및 PDF 주석은 미확인. 적용 제안은 Tier C 추론.
