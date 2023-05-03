# 이미지 출력하기

일단 불러올 이미지 아무거나 출력 디렉토리에 복사해두세요.<br>
![image](https://user-images.githubusercontent.com/71429443/227815961-be08836b-440d-47c0-b222-9ac18336fa2c.png)
## Scene 와 Canvas의 차이점
이 문서에서는 Scene 또는 Canvas를 이용해서 이미지를 출력하는 방법을 서술합니다.<br><br>
그래서 그전에 장면이라는 객체와 두 기능의 차이점을 설명해드리겠습니다.
### 장면
장면은 하나의 레이어입니다. 그리고 무언가를 출력하기 위한 기능이 담겨있습니다.<br>
대표적으로 Scene와 Canvas가 있습니다.<br>
그리고 장면마다 출력하는 방식이 다릅니다.
### Scene
흔히 블럭코딩에서 찾아볼수 있는 (예: 엔트리) 장면 시스템입니다.<br>
여러 객체를 담고 관리하는 장면입니다.<br>
Scene 에는 직사각형을 출력하는 Rectangle 객체, 이미지를 출력하는 Sprite 객체, 또는 글자를 출력하는 Textbox 객체를 추가할수 있습니다.
### Canvas
Javascript를 해보신 분들이 있다면 짐작할수 있듯,<br>
직접 출력할 위치와 크기, 그리고 필요한 값(RGBA값, 반지름값 등)을 입력해서 출력해야하는 장면입니다. (Canvas도 장면으로 취급됩니다.)<br>
매우 수동적인 장면이며, 빠르게 입자 효과를 렌더링 해야하거나, Scene에서 다루기엔 객체를 너무 많이 추가해야되는 경우에 사용됩니다.<br>
이외에도 최적화를 위해 사용되기도 합니다. (물론 어떻게 코딩하느냐에 처리 속도가 달라지겠죠?)
## Scene 를 사용시.

Tuturial 탭처럼 기본적으로 장면 하나를 준비해둡니다.
```csharp
using JyunrcaeaFramework;

class Program
{
    static void Main()
    {
        Framework.Init("tutorial", 614, 614, null, null, new());
        Window.BackgroundColor = new();
        Display.AddScene(new NothingScene());
        Framework.Run();
    }
}

class NothingScene : Scene
{
    public override void WindowQuit()
    {
        Framework.Stop();
    }
}
```

그 후 'Sprite' 를 상속한 새로운 클래스를 만드세요.
그리고 base() 안에 인자로 ``new TextureFromFile("파일명")`` 을 추가하세요.
```csharp
class Image : Sprite
{
    public Image() : base(new TextureFromFile("Icon.png"))
    {

    }
}
```

그리고 처음에 만든 장면 클래스에 생성자 함수를 만들고 그 안에 'AddSprite()' 함수와 인자로 저 객체를 새로 생성해 전달하세요.
```csharp
public NothingScene()
{
    this.AddSprite(new Image());
}
```

그러면 창 크기를 조절해도 항상 가운데에 이미지가 출력되는 멋진 프로그램이 완성됩니다!<br>
![image](https://user-images.githubusercontent.com/71429443/227816277-b9e03648-9eb5-4643-a191-59b6fe4e938d.png)

## Canvas 사용

기본적인 프레임워크 사용 준비 및 'Canvas'를 상속한 클래스를 하나 만들어두세요.
```csharp
using JyunrcaeaFramework;

class Program
{
    static void Main()
    {
        Framework.Init("tutorial", 614, 614, null, null, new());
        Window.BackgroundColor = new();
        Display.AddScene(new NothingScene());
        Framework.Run();
    }
}

class NothingScene : Canvas
{
    public override void WindowQuit()
    {
        Framework.Stop();
    }
}
```
이후의 과정은 조금 복잡합니다. 잘 따라오세요.

1. 그 클래스 내에 텍스쳐를 저장할 'TextureFromFile' 변수를 만든뒤 new() 함수에 인자로 파일 경로 문자열을 집어넣으세요.
2. 'Start' 함수를 override 한뒤 'AddUsingTexture' 함수에 인자로 전에 생성한 이미지 변수를 넣으세요.
3. 클래스 내 RectSize 변수를 만든뒤 new 함수에 인자로 원하는 위치와 크기를 입력하세요.
4. 'Render' 함수를 override 한뒤, 그 안에서 내부적으로 제공하는 'Renderer' 클래스 안 'Texture' 함수를 꺼내 인자로
전에 만든 이미지와 크기 변수를 집어넣으세요.
```csharp
class NothingScene : Canvas
{
    TextureFromFile Image = new("Icon.png");

    RectSize Size = new(0, 0, 614, 614);

    public override void Start()
    {
        AddUsingTexture(Image);
        base.Start();
    }

    public override void Render()
    {
        Renderer.Texture(Image, Size);
    }

    public override void WindowQuit()
    {
        Framework.Stop();
    }
}
```

그리고 디버깅을 해보면, 창 크기를 변경해도 고정된 위치에 이미지가 뜨는 프로그램이 완성됩니다!<br>
![image](https://user-images.githubusercontent.com/71429443/227817190-bf2ecbf4-b83d-4ee9-a532-fcd10c605c23.png)

## 주의사항
만약 'Stop' 함수를 override 할경우 'base.Stop()' 함수를 지우지 마세요! <bre>
또는 종료하기 이전에 꼭 'base.Stop()' 을 호출해주세요.<bre>
이는 불러온 이미지를 메모리에서 해체하는 명령어가 담긴 함수입니다.