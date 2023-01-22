# Jyunrcaea! Framework 개발환경 준비
(Visual Studio 2022 기준)

Visual Studio 2022 에서 콘솔 프로젝트를 생성하세요.
Release 항목에 들어가서 배포된 압축파일을 받으세요.<br>
![image](https://user-images.githubusercontent.com/71429443/213937873-d51d5140-3e74-4698-a799-17618289080e.png)
<br><br>
그 후 해당 압축파일을 푸신뒤 Jyunrcaea! Framework.dll 파일을 프로젝트 종속성에 참조하세요.
<br>
![image](https://user-images.githubusercontent.com/71429443/213938033-293f9b01-5e59-49b9-9056-26100d826c30.png)
<br><br>
그 다음 Jyunrcaea! Framework.dll 이외의 나머지 파일들을 모두 프로젝트에 복사한뒤 속성에서 '항상 복사'로 설정하세요.
<br>
![image](https://user-images.githubusercontent.com/71429443/213938164-69a5c5a3-078f-4c6e-9c03-a6a66232c0d3.png)
![image](https://user-images.githubusercontent.com/71429443/213938228-c0c62365-de79-4f33-a4f5-76912ee1c1d1.png)
<br><br>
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
 public override void WindowQuit() {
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
![image](https://user-images.githubusercontent.com/71429443/213938285-492b936f-3807-430c-befe-c49e923fc2e7.png)

# 마지막으로
Jyunrcaea! Framework 는 아직 안정적인 상태가 아니기에 모든 기능들의 문서를 작성하기에는 여유가 없습니다...<br>
이미 이보다 좋은 게임엔진(Unity, Godot) 또는 프레임워크(MonoGame) 이 존재하기에, 그것을 사용하는걸 권장드리는 편입니다.<br>
만약 이 프레임워크를 꼭 사용하시겠다는 의향이 있다면 문의 주세요 :)...
(이메일이나 디스코드로요...)


