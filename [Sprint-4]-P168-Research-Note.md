# Research Topic
## 해당 백로그
|코드|백로그|소요 시간|우선순위|설명|
|:--:|:-----|:-----:|:-----:|:---|
|P168 | Export (1) Research and Test | 2 | 높음 | 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다. 또한, 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.

<br/>

## 참고할 스프린트4 킥오프 회의록 내용
* [Export 관련 예상 추가 태스크](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#export-%EA%B4%80%EB%A0%A8-%EC%98%88%EC%83%81-%EC%B6%94%EA%B0%80-%ED%83%9C%EC%8A%A4%ED%81%AC)
* [최종 게임 산출물 형태](https://github.com/2024FALL-SWPP/team-project-for-2024-fall-swpp-team-14/wiki/%5BSprint-4%5D-Kickoff-Meeting#sprint4-specific-agenda)

<br/>

## 필요 리서치 내용
* 어떤 형태로 Export해서 데모를 제공할 지 미리 리서치하여 Export 가이드라인 및 형식 등을 정의합니다.
    * 우리 게임이 무거운 편이므로 적절한 포맷을 찾는 것이 필요 (테스트를 통한 검증 필요)
    * 사례 제보: https://play.unity.com/en/games/b0fb57c7-7c20-4c9a-bf39-76daaa14cb37/webgl-builds
* 미리 현재의 게임 상태를 기준으로 Export를 시험 삼아 진행합니다.

<br/>

-----------------------

<br/>

# 리서치 내용
* WebGL 형태 Export를 우선 시도, Web 기반이라 잘 동작하지 않을 가능성이 커 Graphic 품질을 낮추어서 진행.
* Color Space Incompatiblility error 발생.
    * Color Space를 Gamma에서 Linear 형식으로 변경하여 해결.
* 전체화면으로 고정되어 기대하는 해상도인 1920x1080 사이즈가 아닌 경우가 발생함을 확인.
    * Edit > Project Settings > Player > Resolution and Presentation에서 화면 해상도 고정하는 옵션 수정 + 창모드로 하여 해결.
* Export 결과 빌드 과정 중 에러가 발생하였으나, 일반적으로 발생하는 에러라 원인을 파악할 수 없었음.
    * .exe 파일으로 빌드하는 방향으로 전략 수정.
* .exe 형태의 Export는 정상적으로 진행되고, 게임 실행도 Unity 내에서보다 매끄럽게 실행됨을 확인.
