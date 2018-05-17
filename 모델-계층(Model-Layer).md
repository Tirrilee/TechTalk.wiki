## Overview

Django1.11 버전 Document에서 모델계층(Model Layel)파트를 읽고 정리한 내용입니다.

## 목차

- Models
- 퀴리집합
- 모델 인스턴스
- 마이그레이션
- 심화
- 그 외

## Model

### 모델소개
- 각 모델은 [django.db.models.Model](https://docs.djangoproject.com/ko/1.11/ref/models/instances/#django.db.models.Model)의 하위 클래스이다.