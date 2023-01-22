# Jyunrcaea! Framework 개발환경 준비

(Visual Studio 2022 기준)

콘솔 프로젝트를 생성하세요.

Release 항목에 들어가서 배포된 압축파일을 받으세요.

그 후 해당 압축파일을 푸신뒤 Jyunrcaea! Framework.dll 파일을 프로젝트 종속성에 참조하세요.

그 다음 Jyunrcaea! Framework.dll 이외의 나머지 파일들을 모두 프로젝트에 복사한뒤 속성에서 '항상 복사'로 설정하세요.

이렇게 준비는 끝납니다.

# 창 띄우기

먼저 'Framework.Init' 함수를 호출해 창을 준비해두세요.
```cs
using JyunrcaeaFramework;

class Program {
 static void Main() {
  Framework.Init("tutorial",720,480,null,null,new());
 }
}
```
그 후 'Scene' 를 상속한 새 클래스를 생성하신뒤,

창 종료 버튼을 눌렀을때 끄기 위해, 'WindowQuit' 를 오버라이드 하세요.
그후 'Framework.Stop' 함수를 호출하세요.
```cs
class NothingScene : Scene {
 public override WindowQuit() {
  Framework.Stop();
 }
}
```
그 다음 'Display.AddScene' 함수에 해당 클래스를 인자로 넘기세요.
그후 'Framework.Run' 함수를 실행하면 됩니다.
```cs
using JyunrcaeaFramework;

class Program {
 static void Main() {
  Framework.Init("tutorial",720,480,null,null,new());
  Display.AddScene(new NothingScene());
  Framework.Run();
 }
}
```
그럼 창을 띄우는데 성공하게 됩니다.

