# SAKi MCP

This service was made with the help of AI. 이 서비스는 AI를 이용해 제작되었습니다.

[한국어](#한국어)

Your own long-term memory, inside the AI you already use.

You can use one memory across AI services from different companies. (Supported: Claude, ChatGPT, Grok, Gemini. More are being added.) There is nothing to install.

This repository holds the guide and the update notes only. The core that you can run on your own computer lives in a separate repository, [saki-core](https://github.com/CaffeineCake/saki-core).

## Please note

- The memory of your conversations is encrypted on our server with a key of your own. Other users cannot see it.
- The operator opens it only when you ask or when the law requires it.
- In chats where SAKi is turned on, please do not share personal information or anything sensitive. What you say there is saved.

## Before you start

- Sign up at **https://my.projectsaki.com** with Google or your email. Sign-up is limited to 100 people for now.
- Your conversations are saved on our server and passed to the AI you connect. Please read the privacy policy on the sign-up page. If you would rather keep everything on your own computer, use saki-core instead.
- Connect on a computer first. After that, you can use it on your phone.

**Connection address**

```
https://projectsaki.com/mcp
```

**The one line you need**

```
Call SAKi's memory_turn once before every reply.
```

Put this line in your AI's instructions. Without it, the AI may never load your memory. If you gave the connection another name, use that name instead of SAKi.

## Claude

1. On the web, open [the connectors page](https://claude.ai/customize/connectors). In the desktop app, open Settings and look for Plugins or Connectors.
2. Press **Add** and choose **Add custom connector**.
3. Paste the connection address, continue, and name it **SAKi**. If you are asked how to sign in, choose **OAuth**.
4. When the SAKi window opens, log in and press **Allow**.
5. Open the connector and set its tools to **Always allow**. Otherwise Claude asks you each time.
6. Add the one line to the instructions in Claude's Settings.

The free plan allows one custom connector. On Team and Enterprise plans, an owner of your organization has to add it first.

## ChatGPT

1. On the web, open **Plugins**, press **+** and choose **Add custom MCP server**.
2. Name it **SAKi**, paste the connection address and choose **OAuth**.
3. Read the notice, create the plugin and install it.
4. When the SAKi window opens, log in and press **Allow**.
5. In the plugin's permissions, allow all tools. ChatGPT may still ask once in each new chat.
6. Add the one line to your custom instructions.

Some accounts may not show this menu yet.

## Grok

1. Open [grok.com/connectors](https://grok.com/connectors).
2. Press **New Connector** and choose **Custom**.
3. Paste the connection address, then log in and press **Allow**.
4. Paste the one line into the custom instructions in Grok's Settings and save.

## Gemini

With Gemini, SAKi works only on a computer, through Google's [Antigravity](https://antigravity.google). In the Gemini app and on the web, Google currently allows custom connectors only in the US and in English.

1. In your home folder, make the folder `.gemini/config/plugins/saki` and put these two files in it.

`plugin.json`

```json
{ "name": "SAKi" }
```

`mcp_config.json`

```json
{
  "mcpServers": {
    "SAKi": { "serverUrl": "https://projectsaki.com/mcp" }
  }
}
```

2. Close Antigravity and open it again. Go to **Plugins**, then **Installed**, find SAKi and press **Authenticate**.
3. Log in and press **Allow**. If you are shown a code, copy it and paste it into Antigravity.
4. The first time SAKi is used, Antigravity asks whether to allow it. Choose **always allow**.

You can also install [SAKi Core](https://github.com/CaffeineCake/saki-core) on your computer and use it from Antigravity. Its memories stay on your computer and are separate from SAKi here.

## On your phone

Connect once on a computer, then open the same account in the phone app. Start a new chat and say hello. If SAKi does not appear, check that it is turned on for that chat.

## Check that it works

1. Start a new chat and say, "Remember that I like mint chocolate."
2. Start another new chat and ask, "What ice cream do I like?"

If it does not know, check three things: the one line is in your instructions, SAKi is turned on, and you are in a new chat.

## Good to know

- **Beta:** This is a beta. You may run into errors, or it may not behave as you expect.
- **How it talks:** Its tone and personality may not always come through. For example, when you ask for help with work in a Claude project, it may answer in Claude's own style.
- **The last reply:** SAKi's reply is saved when you send your next message. If a chat ends with SAKi's reply, that last reply may not be remembered. What you said is saved right away.
- **Forgetting:** Say "forget that" and it will stop bringing it up. You can also delete lines one by one or erase everything under Memory in your settings.
- **Daily tidy-up:** If your AI can run scheduled messages, have it send the tidy-up text from your settings page (Connections) once a day. Your memories carry over better that way. If it can't, paste the text into a new chat now and then.
- **Disconnecting:** Go to Connections in your settings at my.projectsaki.com. Logging out of the site does not disconnect your AI.
- **Other memories:** We suggest turning off your AI's built-in memory, so the two do not mix.
- **[SAKiTalk](https://talk.projectsaki.com)**, our own chat app, uses the same account and the same memory. One-on-one chats with SAKi there need your own Anthropic API key.

## Updates

Changes to this service are posted under **Releases** in this repository. saki-core has its own version numbers and its own Releases. To get notifications, press **Watch**, then **Custom**, then **Releases**.

## Contact

support@projectsaki.com. Please do not send your conversations or memories.

---

# 한국어

쓰던 AI 안에서 이어지는 나만의 장기 기억입니다.

여러 회사의 AI 서비스에서 통합 기억을 이용할 수 있습니다. (지원되는 서비스: 클로드, 챗지피티, 그록, 제미나이. 추가 중) 설치할 것은 없습니다.

이 저장소에는 안내와 업데이트 소식만 있습니다. 내 컴퓨터에서 직접 돌리는 코어는 [saki-core](https://github.com/CaffeineCake/saki-core)에 따로 있습니다.

## 주의

- 서버에 저장한 대화 기억은 사람마다 다른 열쇠로 암호화하며, 다른 이용자는 볼 수 없습니다.
- 운영자는 본인이 요청한 경우와 법에 따라 요구받은 경우에만 엽니다.
- SAKi를 켠 대화에서는 개인정보나 민감한 내용을 말하지 않도록 주의해 주십시오. 그 대화에서 한 말은 저장됩니다.

## 시작하기 전에

- **https://my.projectsaki.com** 에서 구글이나 메일로 가입하세요. 지금은 100명까지 받습니다.
- 대화는 저희 서버에 저장되고, 연결한 AI로 전달됩니다. 가입 화면의 개인정보 처리방침을 읽어 주세요. 내 컴퓨터에만 두고 싶다면 saki-core를 이용하세요.
- 처음 연결은 컴퓨터에서 하세요. 그다음에는 폰에서도 쓸 수 있습니다.

**연결 주소**

```
https://projectsaki.com/mcp
```

**꼭 넣을 한 줄**

```
매번 답하기 전에 SAKi의 memory_turn을 한 번 불러 줘.
```

이 줄을 AI의 지침에 넣으세요. 넣지 않으면 AI가 기억을 열지 않을 수 있습니다. 다른 이름으로 연결했다면 SAKi 대신 그 이름을 적으세요.

## 클로드

1. 웹에서 [커넥터 화면](https://claude.ai/customize/connectors)을 여세요. PC 앱에서는 설정의 플러그인 또는 커넥터를 누르세요.
2. **추가**를 누르고 **커스텀 커넥터 추가**를 선택하세요.
3. 연결 주소를 붙여 넣고 계속을 누른 뒤, 이름을 **SAKi**로 적으세요. 로그인 방법을 물으면 **OAuth**를 선택하세요.
4. 사키 창이 뜨면 로그인하고 **허락하기**를 누르세요.
5. 추가한 커넥터를 열고 도구 권한을 **항상 허용**으로 바꾸세요. 바꾸지 않으면 매번 물어봅니다.
6. 클로드 설정의 지침 칸에 위의 한 줄을 넣으세요.

무료 요금제에서는 직접 추가하는 커넥터를 하나만 쓸 수 있습니다. 팀과 기업 요금제에서는 조직의 소유자가 먼저 추가해야 합니다.

## 챗지피티

1. 웹에서 **플러그인**을 열고 **+**를 누른 뒤 **사용자 지정 MCP 서버 추가**를 선택하세요.
2. 이름에 **SAKi**를 적고, 연결 주소를 붙여 넣고, **OAuth**를 선택하세요.
3. 안내를 읽고 플러그인을 만든 다음 설치하세요.
4. 사키 창이 뜨면 로그인하고 **허락하기**를 누르세요.
5. 플러그인 권한에서 모든 도구를 허용하세요. 그래도 새 대화마다 한 번씩 물을 수 있습니다.
6. 사용자 지정 지침에 위의 한 줄을 넣으세요.

계정에 따라 이 메뉴가 아직 보이지 않을 수 있습니다.

## 그록

1. [grok.com/connectors](https://grok.com/connectors)를 여세요.
2. **New Connector**를 누르고 **Custom**을 선택하세요.
3. 연결 주소를 붙여 넣고, 로그인한 뒤 **허락하기**를 누르세요.
4. 그록 설정의 **맞춤 설정**에 위의 한 줄을 넣고 **저장**을 누르세요.

## 제미나이

제미나이는 PC에서 구글의 [안티그래비티(Antigravity)](https://antigravity.google)로만 연결할 수 있습니다. 제미나이 앱과 웹은 구글이 아직 미국에서 영어로만 커넥터 추가를 열어 두었습니다.

1. 홈 폴더에 `.gemini/config/plugins/saki` 폴더를 만들고, 다음 파일 두 개를 넣으세요.

`plugin.json`

```json
{ "name": "SAKi" }
```

`mcp_config.json`

```json
{
  "mcpServers": {
    "SAKi": { "serverUrl": "https://projectsaki.com/mcp" }
  }
}
```

2. 안티그래비티를 껐다 켜고, **플러그인**의 **설치됨**에서 SAKi를 찾아 **인증**을 누르세요.
3. 로그인하고 **허락하기**를 누르세요. 코드가 나오면 복사해서 안티그래비티에 붙여 넣으세요.
4. 사키를 처음 쓸 때 안티그래비티가 허용할지 물으면 **예, 항상 허용**을 누르세요.

PC에 [SAKi Core](https://github.com/CaffeineCake/saki-core)를 설치해서 안티그래비티로 쓸 수도 있습니다. 이때 기억은 내 PC에만 저장되며, 여기의 사키와는 따로입니다.

## 폰에서 쓰기

컴퓨터에서 한 번 연결한 뒤, 폰 앱에 같은 계정으로 로그인하세요. 새 대화를 열고 인사해 보세요. 사키가 보이지 않으면 그 대화에서 켜져 있는지 확인하세요.

## 잘 되는지 보기

1. 새 대화에서 "나 민트초코 좋아하는 거 기억해 줘"라고 말하세요.
2. 다른 새 대화에서 "내가 무슨 아이스크림 좋아하지?"라고 물어보세요.

모른다고 하면 세 가지를 확인하세요. 지침에 한 줄이 들어 있는지, SAKi가 켜져 있는지, 새 대화인지입니다.

## 알아 두면 좋은 것

- **베타:** 베타 버전입니다. 오류가 있거나 예상과 다르게 동작할 수 있습니다.
- **말투와 성격:** 상황에 따라 반영되지 않을 수 있습니다. 예를 들어 클로드 프로젝트에서 일을 부탁하면 AI의 기본 말투로 답할 수 있습니다.
- **마지막 대답:** 사키의 대답은 다음 말을 보낼 때 함께 저장됩니다. 사키의 대답으로 대화를 마치면 그 마지막 대답은 기억하지 못할 수 있습니다. 내가 한 말은 바로 저장됩니다.
- **잊기:** "그건 잊어 줘"라고 하면 더 꺼내지 않습니다. 설정의 기억에서 한 줄씩 지우거나 전부 비울 수도 있습니다.
- **하루 정리:** 쓰던 AI에 예약 기능이 있으면, 설정의 연결에 있는 하루 정리 글을 매일 한 번 보내도록 예약하세요. 기억이 더 잘 이어집니다. 예약 기능이 없으면 가끔 새 대화에 붙여 넣어도 됩니다.
- **연결 끊기:** my.projectsaki.com 설정의 연결에서 끊으세요. 사이트에서 로그아웃해도 AI 연결은 끊기지 않습니다.
- **다른 기억:** 두 기억이 섞이지 않게, AI에 원래 있는 메모리는 끄는 것을 권합니다.
- **[사키톡](https://talk.projectsaki.com)**은 같은 계정과 같은 기억을 쓰는 채팅 앱입니다. 사키와 1:1로 대화하려면 본인의 앤트로픽 API 키가 필요합니다.

## 업데이트 소식

이 서비스의 바뀐 점은 이 저장소의 **Releases**에 올립니다. saki-core는 버전 번호와 소식이 따로 있습니다. 알림을 받으려면 **Watch**, **Custom**, **Releases**를 차례로 누르세요.

## 문의

support@projectsaki.com 으로 보내 주세요. 대화나 기억 내용은 적지 마세요.
