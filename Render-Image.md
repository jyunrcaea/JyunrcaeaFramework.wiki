# 이미지 출력하기

일단 불러올 이미지 아무거나 출력 디렉토리에 복사해두세요.<br>
![image](https://user-images.githubusercontent.com/71429443/227815961-be08836b-440d-47c0-b222-9ac18336fa2c.png)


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
    public NothingScene()
    {
        this.AddSprite(new Image());
    }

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