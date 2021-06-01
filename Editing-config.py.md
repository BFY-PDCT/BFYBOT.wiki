## KR

BFYBOT에서 정상적인 작동을 위해서는 config.py 파일에서 Owner Setting 부분을 편집하여야 합니다.

해당 부분은 다음과 같이 이루어져 있습니다:
```
# owner - owner IDs as list / 소유자(슈퍼오너)의 ID를 리스트로 모두 입력해주세요.
# token - bot token / 봇 토큰
# invlink - invite link / 초대 링크
# vernum - version info / 버전 정보
# prefix - prefix / 프리픽스
# botname - bot's name / 봇 이름
# hasmusic - whether there is a music function / 음악 기능을 추가로 제공하는지
# botcolor - bot color / 봇의 색상
# musicstr - notice about music function
# helpmusicstr - help command of music function
# For detailed guide, see https://github.com/BFY-PDCT/BFYBOT/wiki/Editing-config.py

# Owner Setting
owner = [0]
token = ""
invlink = ""
vernum = "v1.5.0"
prefix = [""]
botname = ""
hasmusic = False
report = False
botcolor = 0x008EFE
musicstr = "음악 기능은 외부 프로그램을 통해 제공됩니다."
helpmusicstr = "#help를 입력해주세요."
# End
```

먼저, owner에는 소유자의 ID를 리스트로 모두 입력합니다. 예를 들어 소유자 ID가 721491114275766343, 792700217467994122이라면 'owner = [721491114275766343, 792700217467994122]`으로 쓰면 됩니다.

다음은 봇 토큰 입력입니다. 봇 토큰을 생성하는 방법은 인터넷에 많으니 생략하겠습니다. 봇 토큰의 양쪽을 큰따옴표로 묶어 입력해주세요. 예를 들어 토큰이 bfyxxxxxxxxx이라면 `token = "bfyxxxxxxxxx"`으로 쓰면 됩니다.

invlink에는 봇을 초대하는 링크를 입력합니다. 필요에 따라 사용하시면 되며, 개인 서버에서의 사용과 같은 초대가 필요하지 않은 경우는 입력하지 않고 사용하셔도 괜찮습니다.

vernum은 수정하지 않으셔도 됩니다.

prefix는 봇을 부를 때 쓸 단어입니다. '파랭아'로 설정시 봇을 부를때 '파랭아 안녕'과 같이 사용할 수 있으며, '노랭아'로 설정시에는 '노랭아 안녕'과 같이 사용이 가능합니다. 비워놓을시 오류가 발생할 수 있습니다. 양쪽을 큰따옴표로 묶어 입력해주세요.

botname은 봇의 이름이며, 몇몇 명령어에서 봇이 자신을 부를때 쓸 호칭을 설정할 수 있습니다. 양쪽을 큰따옴표로 묶어 입력해주세요.

hasmusic은 음악 기능을 추가로 제공하는지 여부입니다. 같은 봇에서 음악 기능도 동시에 사용한다면 유용하게 사용하실 수 있습니다. True 혹은 False로 입력해주세요.

report에 대한 설명은 추후 추가될 예정입니다.

botcolor은 봇이 사용할 색상입니다. 0x??????형식의 hex color code를 입력하시면 됩니다. 기본값은 파랑색입니다.

musicstr은 hasmusic이 True일때 표시되며, 음악봇에 대한 정보를 입력하실 수 있습니다.

helpmusicstr은 hasmusic이 True일때 표시되며, 음악봇의 도움말 명령어를 설정하실 수 있습니다.

수정이 끝난 다음엔 파일이 저장되었는지 꼭 확인해주세요 :)

## EN
