# Podnect - 갤럭시 에어팟 자동 연결 앱

갤럭시에서 에어팟(AirPods)이 자동으로 연결되지 않을 때 쓰는 안드로이드 앱입니다. 에어팟을 케이스에서 꺼내면 폰에 자동으로 연결합니다. [English](#english)

### [⬇ Podnect 1.2 APK 바로 받기](https://github.com/cvcvcx9/podnect/releases/download/v1.2/Podnect-1.2.apk)

설치 전에 [설치 방법](#설치)을 읽어 주십시오.

> **시험판입니다.** 지금까지 Galaxy S24+(Android 17)와 AirPods Pro 3에서만 확인했습니다. 다른 기종에서 써 본 결과를 [Issues](../../issues)에 알려 주십시오.

<p>
  <img src="images/main.png" width="260" alt="첫 화면: 연결 상태와 배터리">
  <img src="images/settings.png" width="260" alt="설정 화면">
</p>
<img src="images/card.png" width="360" alt="연결되면 화면 아래에 뜨는 배터리 카드">

## 이런 문제가 있을 때 쓰십시오

- 에어팟을 케이스에서 꺼내도 갤럭시에 자동 연결이 안 됩니다.
- 매번 블루투스 설정을 열어 에어팟을 직접 눌러야 연결됩니다.
- 맥이나 아이패드에서 에어팟을 쓴 뒤에 갤럭시로 다시 연결되지 않습니다.

소리 끊김, 작은 음량, 통화 마이크 문제는 이 앱으로 해결되지 않습니다.

## 하는 일

- 케이스에서 꺼낸 AirPods가 폰에 연결되지 않으면, 앱이 대신 연결을 요청합니다.
- 연결되면 왼쪽·오른쪽·케이스 배터리를 카드로 보여 주고 짧은 확인음을 냅니다.
- 조금 전까지 맥이나 아이패드에서 쓰고 있었으면 그 기기가 먼저 연결하도록 5초 기다립니다. 설정에서 끌 수 있습니다.
- 폰이 다른 블루투스 이어폰이나 스피커를 쓰는 중이면 자동으로 연결하지 않습니다.

## 설치

필요한 것: Android 12 이상, 블루투스 설정에 이미 등록한 AirPods.

1. [Podnect-1.2.apk](https://github.com/cvcvcx9/podnect/releases/download/v1.2/Podnect-1.2.apk)를 받으십시오. 다른 버전은 [Releases](../../releases)에 있습니다.
2. 받은 파일을 여십시오. 폰이 물으면 "출처를 알 수 없는 앱" 설치를 허용하십시오.
3. 앱을 열고 "근처 기기" 권한을 허용하십시오. 이 권한은 꼭 필요합니다.
4. 안내에 따라 배터리 "제한 없음", 알림, "다른 앱 위에 표시"를 켜십시오. 나중에 켜도 됩니다.
5. 화면에 나온 AirPods가 내 것인지 확인하십시오. 아니면 "다른 기기 선택"을 누르십시오.
6. AirPods를 케이스에 넣고 뚜껑을 닫으십시오. 20초 뒤에 다시 꺼내 연결되는지 확인하십시오.

갤럭시에서 설치가 막히면 설정에서 "보안 위험 자동 차단"이 켜져 있는지 확인하십시오. 이 기능을 끄면 다른 앱의 설치도 막지 않게 되므로, 설치한 뒤 다시 켜십시오.

### "잠재적으로 유해한 앱 감지됨" 경고가 나올 때

스토어가 아닌 곳에서 받은 앱이라 설치할 때 확인 화면이 두 번 나올 수 있습니다.

1. **설치 전, Google Play 프로텍트:** 앱 검사를 권하면 검사하십시오. 이전 이름인 PodLink 1.1은 2026년 12월 17일 Galaxy S24+에서 검사를 통과했습니다. Podnect 1.2의 검사 결과는 따로 기록하지 않았습니다. 1.2는 이름만 바꾼 버전이고 동작은 1.1과 같습니다.
2. **설치 후, 갤럭시:** "잠재적으로 유해한 앱 감지됨"이라는 경고가 나올 수 있습니다. 위와 같은 폰에서도 Google 검사를 통과한 뒤에 나왔습니다. Podnect 1.2를 설치할 때도 같은 폰에서 나왔습니다(2026년 12월 18일). 삼성이 이 앱을 어떤 기준으로 골랐는지는 확인하지 못했습니다.

경고를 무시하기 전에 아래를 확인하십시오.

- 이 저장소의 [Releases](../../releases)에서 직접 받은 파일입니까? 메신저나 문자로 받은 파일이면 설치하지 마십시오.
- 파일의 SHA-256 값이 Releases에 적힌 값과 같습니까?
- 앱이 요구하는 [권한](#권한)이 이해됩니까?

확인한 뒤에도 쓰고 싶으면 경고 화면에서 앱을 삭제하지 않고 계속하십시오. 확실하지 않으면 삭제하십시오. 이 경고 때문에 Play 프로텍트나 갤럭시의 보안 기능을 끌 필요는 없습니다.

자동 업데이트는 없습니다. 새 버전은 Releases에서 받아 덮어 설치하십시오. 설정은 유지됩니다.

## 알려진 한계

- 폰 제조사에 따라 연결 요청을 거부할 수 있습니다. 그러면 앱에 "이 기기에서는 지원하지 않습니다"가 나옵니다. 앱이 안드로이드의 공개되지 않은 연결 기능을 쓰기 때문입니다.
- 신호로는 AirPods의 모델만 알 수 있고 주인은 알 수 없습니다. 같은 모델을 쓰는 사람이 바로 옆에 있으면 잘못 판단할 수 있습니다. 화면의 배터리도 잠깐 틀리게 나올 수 있습니다.
- AirPods를 직접 끊은 뒤 15초 동안은 다시 연결하지 않습니다.

## 권한

| 권한 | 쓰는 곳 |
|---|---|
| 근처 기기 (블루투스 연결·검색) | AirPods의 신호 감지, 오디오 연결 요청. 위치를 알아내는 데 쓰지 않습니다. |
| 알림 | 다른 앱을 쓰는 중에도 연결 팝업 표시 |
| 다른 앱 위에 표시 | 화면 아래의 배터리 카드 |
| 배터리 제한 없음 요청 | 폰이 절전 상태일 때도 감지 |
| 부팅 완료 알림 받기 | 재부팅한 뒤 감지 다시 등록 |

인터넷 권한이 없습니다. 자세한 내용은 [개인정보 안내](PRIVACY.md)에 있습니다.

## 문제 신고

[Issues](../../issues)에 아래 내용을 적어 주십시오.

- 폰 기종과 Android 버전
- AirPods 모델
- 연결이 안 된 시각
- 앱의 설정 → "로그 보기" 화면 사진. 다른 블루투스 기기의 이름이 보이면 가리십시오.

## 소스 코드

이 저장소에는 설명 문서와 설치 파일만 있습니다. 소스 코드는 공개하지 않습니다.

Podnect는 Apple과 관계가 없습니다. AirPods는 Apple Inc.의 상표입니다.

---

## English

**AirPods not connecting automatically to your Samsung Galaxy or Android phone?** Podnect connects them when you take them out of the case, so you do not have to open Bluetooth settings every time.

**This is a test build.** It has only been checked on a Galaxy S24+ (Android 17) with AirPods Pro 3. Please report how it works on other models in [Issues](../../issues).

**Install** (Android 12 or later, AirPods already paired in Bluetooth settings)

1. Download [Podnect-1.2.apk](https://github.com/cvcvcx9/podnect/releases/download/v1.2/Podnect-1.2.apk) and open it. Other versions are in [Releases](../../releases). Allow installing unknown apps if asked.
2. Open the app and allow "Nearby devices" (required). Then set battery usage to "Unrestricted" and allow the alert permissions.
3. Check that the app shows your AirPods, or choose another device.
4. Put the AirPods in the case, close the lid, wait 20 seconds, then take them out.

**"Potentially harmful app" warning:** Samsung phones may show this after installation. Version 1.1, released under the old name PodLink, passed the Google Play Protect scan on a Galaxy S24+ on 17 December 2026, and the Samsung warning still appeared. The Samsung warning also appeared for Podnect 1.2 on the same phone on 18 December 2026; its Play Protect result was not recorded. I do not know the exact rule Samsung uses. Continue only if you downloaded the file from this repository and its SHA-256 matches the one in Releases. If you are not sure, remove the app. You do not need to turn off any security feature for this warning.

**Known limits**

- Some phones may refuse the connection request, because the app uses a non-public Android function.
- The signal shows the AirPods model, not the owner. Someone next to you with the same model can confuse the app.
- There are no automatic updates. Install new versions over the old one.

The app has no internet permission. See [Privacy](PRIVACY.md#english). The source code is not published.

Podnect is not affiliated with Apple. AirPods is a trademark of Apple Inc.
