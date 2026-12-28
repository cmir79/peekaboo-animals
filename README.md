# 까꿍 동물 친구들

두 돌 무렵 아기가 손가락 하나로 노는 동물 까꿍 놀이 웹게임입니다.

**놀러 가기: https://cmir79.github.io/peekaboo-animals/**

- 덤불, 바구니, 바위, 통나무를 누르면 숨어 있던 동물이 울음소리와 함께 나오고 이름을 말해 줍니다.
- 셋을 다 찾으면 풍선이 떠오르며 낮, 노을, 밤이 바뀝니다.
- 농장, 야생, 둘 다 가운데 만날 동물은 시작 화면에서 정합니다. 농장과 야생은 배경이 다릅니다.
- 가족 목소리를 녹음하면 그 목소리로 동물 이름을 말합니다.
- 놀이 중에는 왼쪽 위 버튼을 1초 남짓 꾹 누르면 어른용 설정(소리, 이름 말하기, 농장·야생 고르기, 목소리 녹음, 전체 화면)이 열립니다.
- **녹음은 그 기기의 브라우저에만 저장되고 어디로도 보내지 않습니다.** 이 저장소에도 들어 있지 않습니다.
- 아이폰은 "홈 화면에 추가"한 아이콘과 사파리가 저장 공간을 따로 씁니다. 아이콘으로 연 다음 녹음하세요.

| 사는 곳 | 동물 |
|---|---|
| 농장 | 고양이, 강아지, 토끼, 병아리, 돼지, 젖소, 양, 오리, 닭 |
| 야생 | 곰, 코끼리, 개구리, 사자, 호랑이, 원숭이, 부엉이, 늑대, 펭귄 |

그림과 풍선 터지는 소리 같은 효과음은 모두 코드로 그리고 합성했습니다.

## 말해 주는 목소리

`sounds/say-*.wav` 는 사람이 녹음한 것이 아니라 AI 음성 합성 모델 [SNAP Piper Korean](https://huggingface.co/softguy777/snap_piper_korean_22k)(softguy777, Apache 2.0)으로 만든 음성입니다. 모델은 이 저장소에 들어 있지 않습니다.

## 울음소리 출처

`sounds/` 의 울음소리 파일은 위키미디어 공용의 녹음을 잘라 음량과 잡음을 다듬은 것이며, 각각 원본과 같은 라이선스를 따릅니다. 토끼와 개구리 소리는 코드로 합성합니다.

| 동물 | 원본 | 만든 이 | 라이선스 |
|---|---|---|---|
| 고양이 | [Felis silvestris catus meows.ogg](https://commons.wikimedia.org/wiki/File:Felis_silvestris_catus_meows.ogg) | Tobias Puderer | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| 강아지 | [Barking of a dog.ogg](https://commons.wikimedia.org/wiki/File:Barking_of_a_dog.ogg) | Amada44 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| 병아리 | [Chicks and Cock Sound.ogg](https://commons.wikimedia.org/wiki/File:Chicks_and_Cock_Sound.ogg) | Ready Street | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 돼지 | [Mudchute pig 1.ogg](https://commons.wikimedia.org/wiki/File:Mudchute_pig_1.ogg) | Secretlondon | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| 돼지 | [Mudchute pig 2.ogg](https://commons.wikimedia.org/wiki/File:Mudchute_pig_2.ogg) | Secretlondon | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| 젖소 | [Mudchute cow 1.ogg](https://commons.wikimedia.org/wiki/File:Mudchute_cow_1.ogg) | Secretlondon | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| 곰 | [Bear growl.ogg](https://commons.wikimedia.org/wiki/File:Bear_growl.ogg) | Shizhao | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| 코끼리 | [Elephant voice - trumpeting.ogg](https://commons.wikimedia.org/wiki/File:Elephant_voice_-_trumpeting.ogg) | தகவலுழவன் | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 양 | [Sheep bleating.ogg](https://commons.wikimedia.org/wiki/File:Sheep_bleating.ogg) | earthcalling | [Public domain](https://creativecommons.org/publicdomain/mark/1.0/) |
| 오리 | [Domestic duck sound 01.wav](https://commons.wikimedia.org/wiki/File:Domestic_duck_sound_01.wav) | Ganesh Mohan T | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 닭 | [Rooster crowing.ogg](https://commons.wikimedia.org/wiki/File:Rooster_crowing.ogg) | Filo gèn' | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 사자 | [Lion raring-sound1TamilNadu178.ogg](https://commons.wikimedia.org/wiki/File:Lion_raring-sound1TamilNadu178.ogg) | த\*உழவன் | [Public domain](https://creativecommons.org/publicdomain/mark/1.0/) |
| 호랑이 | [439280 schots angry-tiger.wav](https://commons.wikimedia.org/wiki/File:439280_schots_angry-tiger.wav) | schots | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| 원숭이(일본원숭이 녹음) | [Role-of-vocal-tract-characteristics-in-individual-discrimination-by-Japanese-macaques-(Macaca-srep32042-s2.oga](https://commons.wikimedia.org/wiki/File:Role-of-vocal-tract-characteristics-in-individual-discrimination-by-Japanese-macaques-%28Macaca-srep32042-s2.oga) | Furuyama T, Kobayasi K, Riquimaroux H | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| 부엉이(올빼미 녹음) | [Strix aluco - Tawny Owl XC565861.mp3](https://commons.wikimedia.org/wiki/File:Strix_aluco_-_Tawny_Owl_XC565861.mp3) | Alvaro Ortiz Troncoso | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| 늑대 | [Wolf howls.ogg](https://commons.wikimedia.org/wiki/File:Wolf_howls.ogg) | 원본 페이지 참고 | [Public domain](https://creativecommons.org/publicdomain/mark/1.0/) |
| 펭귄 | [Vocal-individuality-cues-in-the-African-penguin-(Spheniscus-demersus)-a-source-filter-theory-srep17255-s2.oga](https://commons.wikimedia.org/wiki/File:Vocal-individuality-cues-in-the-African-penguin-%28Spheniscus-demersus%29-a-source-filter-theory-srep17255-s2.oga) | Favaro L, Gamba M, Alfieri C, Pessani D, McElligott A | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
