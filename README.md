# Logent Plugin API

Logent 코어와 기능 플러그인이 함께 쓰는 공개 JVM 계약이에요. Android 내부 클래스나
`Context`에 의존하지 않고, JDK 17용 JAR로 발행해요.

## API 5.0 계약

- `LogentPlugin`: 플러그인 식별자·버전, 도구·스킬·프롬프트·서비스·슬래시 커맨드를 선언해요.
- `PluginTool`: 모델에 노출할 스키마·권한·직렬화 정책과 실행기를 제공해요.
- `PluginHost`: 제한된 셸·데스크톱·APK 자산·플러그인 설정·HTTPS와 SSE 스트리밍에 접근해요.
- `PluginService`: 코어가 타입으로 찾는 서비스의 표식이에요.
- `PageRescueService`: 코어 `web_fetch`가 직접 HTTP·Jina로 실패했을 때 구조해요.
- `PluginAiProvider`: `services()` 또는 설정을 읽는 `services(host)`로 AI 백엔드를 기여해요.
  키는 선언된 SECRET 설정에서 읽거나 선택 사항으로 두고, `PluginAiSession`이 완료·
  스트리밍·취소를 맡아요. 코어는 실행 시작 시 세션을 고정해 재시도 중 설정 변경으로
  다른 백엔드에 키를 보내지 않아요. `open(host)`에 전달하는
  호스트의 `aiConversationId`는 코어가 공급하는 불투명한 영속 대화 ID예요. 재시도·도구
  라운드·새 턴에서 유지하고, 새 대화·분기 대화·서브에이전트 대화에는 각각 별도 ID를 써요.
  AI 대화에 바인딩되지 않은 일반 도구 호스트와 기존 호스트의 기본값은 `null`이에요.
- `ApiMessage`·`ApiToolCall`·`ChatResult`·`ToolSpec`: 코어와 프로바이더가 메시지를 복사하지 않고
  같은 대화 계약을 공유해요.
- `PluginSlashCommand`: 모델에 원문을 보내지 않는 슬래시 커맨드를 선언해요.
- `PluginHooks`: 시스템 프롬프트·사용자 프롬프트·도구 호출/결과·세션과 채팅
  수명주기에 개입해요. 채팅 이벤트는 아래 채팅 이벤트 훅 계약을 따라요.
- 설정과 콘텐츠 계약도 이 artifact에서 함께 버전 관리해요.
- `PluginSettingGroup`·`PluginSettingEntry`: 같은 필드 양식으로 여러 항목을 추가·수정·
  삭제해요. `settingGroups()`로 양식을 선언하고 `host.settingEntries()`로 읽어요.
  `writeSettingEntry()`는 전달한 필드만 원자 갱신하며 생략한 필드는 유지해요. 비밀값은
  내보내기·가져오기에서 제외해요. `writeSettingEntryIfUnchanged()`는 기대한 필드 값이
  그대로일 때만 갱신하고, 바뀌거나 삭제됐으면 `false`를 반환해요.
- `PluginDerivedSetting`·`PluginDerivedSettings`: API 5를 명시한 플러그인이 같은 반복 설정
  그룹의 일반 필드에서 유도되는, 사용자가 편집하지 않는 비밀이 아닌 표시값을 선언해요.
  의존 키는 같은 그룹의 일반 필드를 가리키고, 자기참조·중복 키는 선언 단계에서 거부해요.
  그룹·필드의 존재와 일반 필드와 파생 필드 간 키 중복은 호스트가 다시 검증해요.
- `PluginDerivedSettingSnapshot`·`PluginDerivedSettingsHost`: 호스트가 지원할 때만 한 원자
  시점의 항목·표시값·revision을 `derivedSettingSnapshots()`로 읽고,
  `writeDerivedSettingIfCurrent()`로 최신 revision일 때만 원자 저장해요. revision은 호스트가
  발급한 불투명 토큰으로 UI·export·로그에 넣지 않고, 비밀은 파생값에 넣지 않아요.
  일반 설정 export/import에는 파생값을 포함하지 않아요.
- 계약 상수는 `PLUGIN_API_VERSION = 4`, 파생 설정 opt-in 상수는
  `PLUGIN_DERIVED_SETTINGS_API_VERSION = 5`, Maven 버전은 `5.0.1`이에요. 5.0은
  `PluginDerivedSetting`·`PluginDerivedSettings`·`PluginDerivedSettingSnapshot`·
  `PluginDerivedSettingsHost`를 추가했고(5.0.1은 ABI 변경 없이 문서·커밋 고정 정렬 패치예요), 4.6은 채팅 이벤트 훅과
  `PluginChatContext`·`PluginChatMessage`·`PluginDeleteDecision`을 기본 구현으로
  추가했고, 4.5는 `androidContext`와 `requestAndroidPermission()`, 4.4는 반복 설정
  그룹과 설정 기반 서비스 기여를 기본 메서드로 추가했어요. 5.0.x artifact는 API 4 공개
  선언을 그대로 유지하므로 기존 API 4 플러그인은 다시 컴파일할 필요가 없고, 파생 설정을
  쓰는 플러그인만 `apiVersion = PLUGIN_DERIVED_SETTINGS_API_VERSION`을 선언하고 5.0
  호스트가 필요해요.

플러그인은 사용자가 직접 선택한 `.lpg`로 배포되는 신뢰 코드예요. 호스트는 권한 선언을 다시 검사하고,
`ToolAccess.DELEGATE`를 플러그인 도구에 허용하지 않아요.
또한 호스트 앱의 `com.sleepysoong.logent.kernel`(`KernelPlugin`·`KernelPluginHost`)을 선택적으로
구현하면 기존 API 4·5 호환성을 유지한 채 이벤트 버스·서비스·파이프라인·선언형 UI·리플렉션까지 확장할 수 있어요.

## 채팅 이벤트 훅

`PluginHooks.chatEvents`에 `USER_SEND`·`AI_RECEIVE`·`MESSAGE_DELETE`·
`MESSAGE_RESTORE`를 선언하면 코어가 해당 시점의 before*·post 훅을 호출해요.
구독하지 않은 이벤트의 훅은 호출되지 않고, 기본 구현은 아무것도 바꾸지 않아요.

- `PluginChatContext`는 세션 문맥, 메시지 ID, 입력 경로(`COMPOSER`·`VOICE`·
  `SLASH_PROMPT`·`SCHEDULE`·`SUBAGENT`), 대기열 여부, 원본 ID, 부모 세션 ID를
  담아요. 세션·신원·프로바이더·키는 읽기 전용이에요.
- `PluginChatMessage`는 `ApiMessage` 본문과 도구 호출, 이미지, UI 제목·상세·
  오류 여부, 제공자가 보고한 토큰·응답 모델을 모두 담아요. before*가 돌려준
  값은 에코용 사본이 아니라 실제 커밋·삭제·되돌리기 페이로드이고, 중첩된 도구
  호출과 이미지를 포함한 모든 필드를 바꿀 수 있어요.
- `userSent`·`aiReceived`·`messageDeleted`·`messageRestored`는 호스트 메모리와
  저장 큐에 반영된 뒤에 호출돼요. 네트워크 응답이나 디스크 fsync 완료를 뜻하지
  않아요.
- `beforeMessageDelete`가 `PluginDeleteDecision.Deny`를 돌려주면 UI·이력·
  되돌리기·저장 큐를 바꾸지 않고, 호스트는 삭제 성공을 표시하지 않아요.
- 부모 코루틴이 취소되면 `CancellationException`을 그대로 전파해요. 호스트가
  소유한 시간 제한으로 훅이 끝나지 않으면 변경을 버리고 이전 페이로드를 써요.
- 기존 `userMessage` 훅은 모델 요청 직전의 프롬프트만 다듬어요. 대화에 남는
  사용자 메시지 자체는 `USER_SEND` 이벤트가 다뤄요.

## 버전된 artifact 사용

좌표는 **`com.sleepysoong.logent:logent-plugin-api:5.0.1`**이에요. 기본 소비 경로는
GitHub Packages이며, 형제 디렉터리의 소스가 없어도 artifact를 사용할 수 있어요.
GitHub Packages는 공개 패키지 다운로드에도 인증이 필요할 수 있어요.
로컬에서는 `read:packages` 권한 토큰을 환경 변수로만 전달하고 저장소에 기록하지 않아요.
로컬 개발이나 오프라인 빌드에서는 `:plugin-api:publishToMavenLocal`로 로컬 Maven에 발행해 소비할 수도 있어요.

```kotlin
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/logentworld/plugin")
        content { includeModule("com.sleepysoong.logent", "logent-plugin-api") }
        credentials {
            username = providers.environmentVariable("GITHUB_ACTOR").orNull
            password = providers.environmentVariable("GITHUB_TOKEN").orNull
        }
    }
}
dependencies {
    implementation("com.sleepysoong.logent:logent-plugin-api:5.0.1")
}
```

공개 API 패키지는 `com.sleepysoong.logent.plugin`이에요. API 4는 이전 패키지와
바이너리 호환되지 않으므로 소비자도 함께 이관해야 해요.

코어와 공식 플러그인은 `plugin-api.lock`의 `group`, `artifact`, `version`, `repository`,
`commit`을 고정해요. 동적 버전·SNAPSHOT·암묵적인 소스 fallback은 사용하지 않아요.
명시적 개발 옵션 `-PlogentPluginApiSource=true`일 때만 형제 저장소를 composite build로
대체하고, `-PlogentPluginApiMavenLocal=true`일 때만 Maven Local을 검색해요.
두 옵션은 배포용 설정이 아니에요.

## 공개 ABI baseline

공식 [Kotlin Gradle 플러그인의 ABI 검증](https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html)을
사용해요. 직접 만든 소스 문자열 검사기가 아니라 Kotlin/JVM 바이너리에서 공개 시그니처를
덤프하고 `plugin-api/api/`의 baseline과 비교해요. baseline 누락이나 변경은 검사를 실패시켜요.
CI와 Maven 발행은 baseline을 자동 갱신하지 않아요.

```bash
# 최초 baseline 생성 또는 의도한 공개 API 변경 뒤에만 실행해요.
./gradlew :plugin-api:updateKotlinAbi
# 생성된 plugin-api/api/ 덤프 차이를 검토하고 소스와 함께 커밋해요.

# 일반 개발·CI에서는 기존 baseline과 비교해요.
./gradlew :plugin-api:checkKotlinAbi :plugin-api:test
```

호환성을 깨는 변경은 계약 상수와 Maven 주 버전을 함께 올리고 소비자도 함께 이관해요.
공개 시그니처가 같아도 동작 계약이 바뀔 수 있으므로, ABI 검사만으로 의미적 호환성이
증명되지는 않아요.

## 로컬 Maven 발행과 pin 확인

```bash
# 이 저장소에서 실행해요. checkKotlinAbi도 자동으로 실행해요.
./gradlew :plugin-api:publishToMavenLocal

# 코어 저장소에서 고정 파일을 검사해요. API 소스 체크아웃은 필수가 아니에요.
cd ../logent
./scripts/check-plugin-api.sh

# 깨끗한 API 체크아웃의 HEAD·버전까지 확인하려면 실행해요.
./scripts/check-plugin-api.sh --source ../logent-plugin-api

# 의도한 API 소스와 baseline을 커밋한 뒤 새 버전·커밋을 고정해요.
./scripts/lock-plugin-api.sh ../logent-plugin-api
```

커밋되지 않은 API 소스는 정식 pin으로 기록할 수 없어요. 소스를 수정하는 중에는 명시적
소스 개발 옵션을 쓰고, 배포 전에는 깨끗한 체크아웃으로 pin을 갱신해요.
JAR manifest의 `Implementation-Version`, `Logent-Plugin-Api-Commit`과 Maven POM의
`logent.pluginApi.commit`에도 발행 버전·소스 커밋을 남겨요.

## 로컬 검증과 GitHub Packages 릴리스

`gradle.properties`의 `pluginApiVersion`이 발행 버전의 단일 원천이에요.
이 저장소는 GitHub Actions를 두지 않고 `./scripts/install-hooks.sh`로 `.githooks/`를
활성화해 커밋 전 금지 경로·포맷과 푸시 전 공개 ABI·단위 테스트를 로컬에서 검증해요.

패키지 발행이 필요하면 환경에 `GITHUB_ACTOR`, `GITHUB_TOKEN`을 설정해요.
토큰에는 `write:packages` 권한이 필요해요. 값은 명령행 인자·Gradle 설정·로그에 남기지 않아요.

```bash
./gradlew :plugin-api:checkKotlinAbi :plugin-api:test
./gradlew :plugin-api:publishPluginApiPublicationToGitHubPackagesRepository
```

같은 정식 버전을 덮어쓰지 않고, 새 API를 발행할 때는 버전과 소비자 pin을 함께 올려요.

## 라이선스

GPL-3.0이에요. 자세한 내용은 `LICENSE`를 봐 주세요.
