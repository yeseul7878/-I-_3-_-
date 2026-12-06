# 일요일까지 draft 완성!


# 주형
```python
from cs1graphics import *

#==================================================
#장면 1. 야외 배경
#==================================================

#장면 1: 동방박사들이 이동하는 야외의 밤 배경을 만드는 함수

def create_outdoor_background():
    background = Layer()
    
    #어두운 남색 밤하늘 만들기
    sky = Rectangle(1000, 300, Point(500, 150))
    sky.setFillColor("MidnightBlue")
    sky.setBorderColor("MidnightBlue")
    sky.setDepth(100)
    background.add(sky)

    #밤하늘의 작은 별들 만들기
    positions = [(40, 30), (100, 110), (210, 30),
                 (280, 120), (330, 55), (415, 100),
                 (475, 23), (530, 136), (610, 65),
                 (740, 45), (790, 115), (910, 32),
                 (970, 100), (75, 150), (230, 78)]

    for x, y in positions:
        star = Circle(2, Point(x, y))
        star.setFillColor("white")
        star.setBorderColor("white")
        star.setDepth(80)
        background.add(star)

    #달 만들기
    moon = Circle(25, Point(150, 40))
    moon.setFillColor("LightYellow")
    moon.setBorderColor("LightYellow")
    moon.setDepth(70)
    background.add(moon)

    #달의 일부를 가려 초승달 모양 만들기
    shadow = Circle(23, Point(161, 30))
    shadow.setFillColor("MidnightBlue")
    shadow.setBorderColor("MidnightBlue")
    shadow.setDepth(69)
    background.add(shadow)

    #별빛의 가장 바깥쪽 원 만들기
    glow1 = Circle(48, Point(850, 55))
    glow1.setFillColor((39, 37, 112))
    glow1.setBorderColor((39, 37, 112))
    glow1.setDepth(64)
    background.add(glow1)

    #별빛의 두 번째 원 만들기
    glow2 = Circle(38, Point(850, 55))
    glow2.setFillColor((66, 59, 112))
    glow2.setBorderColor((66, 59, 112))
    glow2.setDepth(63)
    background.add(glow2)

    #별빛의 세 번째 원 만들기
    glow3 = Circle(28, Point(850, 55))
    glow3.setFillColor((113, 96, 84))
    glow3.setBorderColor((113, 96, 84))
    glow3.setDepth(62)
    background.add(glow3)

    #별빛의 가장 밝은 안쪽 원 만들기
    glow4 = Circle(18, Point(850, 55))
    glow4.setFillColor((185, 155, 80))
    glow4.setBorderColor((185, 155, 80))
    glow4.setDepth(61)
    background.add(glow4)

    #밝게 빛나는 베들레헴의 별 만들기
    bright_star = Polygon(Point(850, 25),
                          Point(855, 50),
                          Point(875, 55),
                          Point(855, 60),
                          Point(850, 85),
                          Point(845, 60),
                          Point(825, 55),
                          Point(845, 50))

    bright_star.setFillColor((255, 245, 178))
    bright_star.setBorderColor((255, 245, 178))
    bright_star.setDepth(60)
    background.add(bright_star)

    #첫 번째 산 만들기
    mountain1 = Polygon(Point(0, 200),
                        Point(170, 85),
                        Point(350, 200))
    mountain1.setFillColor((28, 48, 38))
    mountain1.setBorderColor((28, 48, 38))
    mountain1.setDepth(50)
    background.add(mountain1)

    #두 번째 산 만들기
    mountain2 = Polygon(Point(200, 200),
                        Point(420, 110),
                        Point(630, 200))
    mountain2.setFillColor((28, 48, 38))
    mountain2.setBorderColor((28, 48, 38))
    mountain2.setDepth(50)
    background.add(mountain2)

    #세 번째 산 만들기
    mountain3 = Polygon(Point(500, 200),
                        Point(740, 95),
                        Point(1000, 200))
    mountain3.setFillColor((28, 48, 38))
    mountain3.setBorderColor((28, 48, 38))
    mountain3.setDepth(50)
    background.add(mountain3)

    #어두운 사막의 땅 만들기
    ground = Rectangle(1000, 100, Point(500, 250))
    ground.setFillColor((81, 66, 54))
    ground.setBorderColor((81, 66, 54))
    ground.setDepth(40)
    background.add(ground)

    #동방박사들이 이동할 흙길 만들기
    road = Rectangle(1000, 50, Point(500, 260))
    road.setFillColor((120, 99, 77))
    road.setBorderColor((120, 99, 77))
    road.setDepth(30)
    background.add(road)

    #배경이 등장인물 뒤에 위치하도록 깊이 설정하기
    background.setDepth(100)

    return background


#장면 1의 야외 배경을 화면에 표시하는 함수
def main1():
    canvas = Canvas(1000, 300)
    canvas.setTitle("The Journey of the Three Wise Men")
    background = create_outdoor_background()
    canvas.add(background)


#==================================================
#장면 2. 집 외부 배경
#==================================================

#장면 2: 동방박사들이 도착한 집의 외부 배경을 만드는 함수
def create_house_exterior():
    background = Layer()

    #어두운 남색 밤하늘 만들기
    sky = Rectangle(1000, 300, Point(500, 150))
    sky.setFillColor("MidnightBlue")
    sky.setBorderColor("MidnightBlue")
    sky.setDepth(100)
    background.add(sky)

    #밤하늘의 작은 별들 만들기
    positions = [(40, 30), (100, 110), (210, 30),
                 (280, 120), (330, 55), (415, 100),
                 (475, 23), (530, 136), (610, 65),
                 (740, 45), (790, 115), (910, 32),
                 (970, 100), (75, 150), (230, 78)]

    for x, y in positions:
        star = Circle(2, Point(x, y))
        star.setFillColor("white")
        star.setBorderColor("white")
        star.setDepth(80)
        background.add(star)

    #달 만들기
    moon = Circle(25, Point(150, 40))
    moon.setFillColor("LightYellow")
    moon.setBorderColor("LightYellow")
    moon.setDepth(70)
    background.add(moon)

    #달의 일부를 가려 초승달 모양 만들기
    shadow = Circle(23, Point(161, 30))
    shadow.setFillColor("MidnightBlue")
    shadow.setBorderColor("MidnightBlue")
    shadow.setDepth(69)
    background.add(shadow)

    #별빛의 가장 바깥쪽 원 만들기
    glow1 = Circle(32, Point(500, 33))
    glow1.setFillColor((39, 37, 112))
    glow1.setBorderColor((39, 37, 112))
    glow1.setDepth(64)
    background.add(glow1)

    #별빛의 두 번째 원 만들기
    glow2 = Circle(27, Point(500, 33))
    glow2.setFillColor((66, 59, 112))
    glow2.setBorderColor((66, 59, 112))
    glow2.setDepth(63)
    background.add(glow2)

    #별빛의 세 번째 원 만들기
    glow3 = Circle(20, Point(500, 33))
    glow3.setFillColor((113, 96, 84))
    glow3.setBorderColor((113, 96, 84))
    glow3.setDepth(62)
    background.add(glow3)

    #별빛의 가장 밝은 안쪽 원 만들기
    glow4 = Circle(13, Point(500, 33))
    glow4.setFillColor((185, 155, 80))
    glow4.setBorderColor((185, 155, 80))
    glow4.setDepth(61)
    background.add(glow4)

    #집 위에서 빛나는 베들레헴의 별 만들기
    bright_star = Polygon(Point(500, 8),
                          Point(505, 28),
                          Point(525, 33),
                          Point(505, 38),
                          Point(500, 58),
                          Point(495, 38),
                          Point(475, 33),
                          Point(495, 28))

    bright_star.setFillColor((255, 245, 178))
    bright_star.setBorderColor((255, 245, 178))
    bright_star.setDepth(60)
    background.add(bright_star)

    #첫 번째 산 만들기
    mountain1 = Polygon(Point(0, 200),
                        Point(170, 85),
                        Point(350, 200))
    mountain1.setFillColor((28, 48, 38))
    mountain1.setBorderColor((28, 48, 38))
    mountain1.setDepth(50)
    background.add(mountain1)

    #두 번째 산 만들기
    mountain2 = Polygon(Point(200, 200),
                        Point(420, 110),
                        Point(630, 200))
    mountain2.setFillColor((28, 48, 38))
    mountain2.setBorderColor((28, 48, 38))
    mountain2.setDepth(50)
    background.add(mountain2)

    #세 번째 산 만들기
    mountain3 = Polygon(Point(500, 200),
                        Point(740, 95),
                        Point(1000, 200))
    mountain3.setFillColor((28, 48, 38))
    mountain3.setBorderColor((28, 48, 38))
    mountain3.setDepth(50)
    background.add(mountain3)

    #집 주변의 땅 만들기
    ground = Rectangle(1000, 100, Point(500, 250))
    ground.setFillColor((81, 66, 54))
    ground.setBorderColor((81, 66, 54))
    ground.setDepth(40)
    background.add(ground)

    #집 앞의 흙길 만들기
    road = Rectangle(1000, 40, Point(500, 270))
    road.setFillColor((120, 99, 77))
    road.setBorderColor((120, 99, 77))
    road.setDepth(30)
    background.add(road)

    #집 입구로 이어지는 길 만들기
    path = Polygon(Point(465, 245),
                   Point(535, 245),
                   Point(570, 300),
                   Point(430, 300))
    path.setFillColor((120, 99, 77))
    path.setBorderColor((120, 99, 77))
    path.setDepth(29)
    background.add(path)

    #집의 구성 요소를 하나로 묶을 레이어 만들기
    house = Layer()

    #집의 벽 만들기
    wall = Rectangle(320, 120, Point(500, 190))
    wall.setFillColor((174, 141, 101))
    wall.setBorderColor((104, 75, 53))
    wall.setBorderWidth(2)
    wall.setDepth(20)
    house.add(wall)

    #집의 지붕 만들기
    roof = Polygon(Point(315, 135),
                   Point(500, 65),
                   Point(685, 135))
    roof.setFillColor((101, 67, 52))
    roof.setBorderColor((64, 44, 36))
    roof.setBorderWidth(2)
    roof.setDepth(19)
    house.add(roof)

    #나무 문 만들기
    door = Rectangle(70, 85, Point(500, 207.5))
    door.setFillColor((101, 67, 52))
    door.setBorderColor((64, 44, 36))
    door.setBorderWidth(2)
    door.setDepth(18)
    house.add(door)

    #나무 문의 세로 무늬 만들기
    for x in [482, 500, 518]:
        line = Path(Point(x, 166), Point(x, 249))
        line.setBorderColor((76, 51, 39))
        line.setBorderWidth(2)
        line.setDepth(17)
        house.add(line)

    #문 손잡이 만들기
    handle = Circle(4, Point(522, 210))
    handle.setFillColor("Gold")
    handle.setBorderColor("Goldenrod")
    handle.setDepth(16)
    house.add(handle)

    #따뜻한 빛이 비치는 창문 두 개 만들기
    for x in [390, 610]:
        window = Rectangle(50, 45, Point(x, 187.5))
        window.setFillColor((255, 218, 133))
        window.setBorderColor((101, 67, 52))
        window.setBorderWidth(5)
        window.setDepth(18)
        house.add(window)

        #세로 창틀 만들기
        vertical = Path(Point(x, 165), Point(x, 210))
        vertical.setBorderColor((101, 67, 52))
        vertical.setBorderWidth(3)
        vertical.setDepth(17)
        house.add(vertical)

        #가로 창틀 만들기
        horizontal = Path(Point(x-25, 187.5),
                          Point(x+25, 187.5))
        horizontal.setBorderColor((101, 67, 52))
        horizontal.setBorderWidth(3)
        horizontal.setDepth(17)
        house.add(horizontal)

    #집을 배경에 추가하기
    house.setDepth(20)
    background.add(house)

    #배경이 등장인물 뒤에 위치하도록 깊이 설정하기
    background.setDepth(100)

    return background


#장면 2의 집 외부 배경을 화면에 표시하는 함수
def main2():
    canvas = Canvas(1000, 300)
    canvas.setTitle("The Journey of the Three Wise Men")
    background = create_house_exterior()
    canvas.add(background)


#==================================================
#장면 3. 집 내부 배경
#==================================================

#아기 예수가 누울 구유와 짚, 침구를 만드는 함수
def create_manger():
    manger = Layer()
    
    #구유의 나무 다리 만들기
    leg1 = Path(Point(685, 230), Point(670, 260))
    leg1.setBorderColor((96, 64, 37))
    leg1.setBorderWidth(9)
    leg1.setDepth(30)
    manger.add(leg1)

    leg2 = Path(Point(805, 230), Point(820, 260))
    leg2.setBorderColor((96, 64, 37))
    leg2.setBorderWidth(9)
    leg2.setDepth(30)
    manger.add(leg2)

    #구유의 나무 몸통 만들기
    box = Polygon(Point(665, 190),
                  Point(825, 190),
                  Point(800, 235),
                  Point(690, 235))
    box.setFillColor((150, 99, 56))
    box.setBorderColor((96, 64, 37))
    box.setBorderWidth(3)
    box.setDepth(20)
    manger.add(box)

    #구유 안의 짚 만들기
    straw = Ellipse(150, 26, Point(745, 190))
    straw.setFillColor((217, 180, 93))
    straw.setBorderColor((217, 180, 93))
    straw.setDepth(19)
    manger.add(straw)

    #부드러운 침구 만들기
    bedding = Ellipse(106, 20, Point(745, 186))
    bedding.setFillColor((238, 225, 199))
    bedding.setBorderColor((238, 225, 199))
    bedding.setDepth(18)
    manger.add(bedding)

    return manger


#장면 3: 구유와 따뜻한 조명이 있는 집 내부 배경을 만드는 함수
def create_house_interior():
    background = Layer()

    #집 내부의 벽 만들기
    wall = Rectangle(1000, 300, Point(500, 150))
    wall.setFillColor((182, 154, 114))
    wall.setBorderColor((182, 154, 114))
    wall.setDepth(100)
    background.add(wall)

    #천장 쪽 가로 나무 들보 만들기
    beam = Rectangle(1000, 22, Point(500, 11))
    beam.setFillColor((91, 59, 38))
    beam.setBorderColor((91, 59, 38))
    beam.setDepth(90)
    background.add(beam)

    #양쪽의 나무 기둥 두 개 만들기
    for x in [12, 988]:
        pillar = Rectangle(24, 198, Point(x, 121))
        pillar.setFillColor((105, 72, 46))
        pillar.setBorderColor((105, 72, 46))
        pillar.setDepth(90)
        background.add(pillar)

    #벽돌 무늬의 가로선 만들기
    for y in range(40, 220, 40):
        line = Path(Point(24, y), Point(976, y))
        line.setBorderColor((164, 138, 100))
        line.setBorderWidth(1)
        line.setDepth(95)
        background.add(line)

    #벽돌 무늬의 세로선 만들기
    for y in range(40, 220, 40):
        if y % 80 == 40:
            positions = [200, 450, 700]
        else:
            positions = [320, 570, 820]

        for x in positions:
            line = Path(Point(x, y), Point(x, y+40))
            line.setBorderColor((164, 138, 100))
            line.setBorderWidth(1)
            line.setDepth(95)
            background.add(line)

    #벽에 퍼지는 따뜻한 조명 효과 만들기
    glow1 = Ellipse(230, 188, Point(810, 105))
    glow1.setFillColor((199, 167, 121))
    glow1.setBorderColor((199, 167, 121))
    glow1.setDepth(94)
    background.add(glow1)

    glow2 = Ellipse(160, 134, Point(810, 105))
    glow2.setFillColor((213, 182, 129))
    glow2.setBorderColor((213, 182, 129))
    glow2.setDepth(93)
    background.add(glow2)

    #나무 바닥 만들기
    floor = Rectangle(1000, 80, Point(500, 260))
    floor.setFillColor((128, 96, 68))
    floor.setBorderColor((128, 96, 68))
    floor.setDepth(80)
    background.add(floor)

    #바닥의 나무판 무늬 만들기
    for y in [240, 270]:
        line = Path(Point(0, y), Point(1000, y))
        line.setBorderColor((108, 80, 56))
        line.setBorderWidth(2)
        line.setDepth(79)
        background.add(line)

    #밤하늘이 보이는 창문 만들기
    window = Rectangle(130, 100, Point(143, 115))
    window.setFillColor("MidnightBlue")
    window.setBorderColor((99, 67, 45))
    window.setBorderWidth(9)
    window.setDepth(70)
    background.add(window)

    #창문 밖의 작은 별들 만들기
    for x, y in [(115, 90), (180, 130)]:
        star = Circle(2, Point(x, y))
        star.setFillColor("LightYellow")
        star.setBorderColor("LightYellow")
        star.setDepth(69)
        background.add(star)

    #창문 밖의 베들레헴의 별 만들기
    bright_star = Polygon(Point(150, 80),
                          Point(154, 96),
                          Point(169, 100),
                          Point(154, 104),
                          Point(150, 120),
                          Point(146, 104),
                          Point(131, 100),
                          Point(146, 96))
    bright_star.setFillColor("Gold")
    bright_star.setBorderColor("Gold")
    bright_star.setDepth(69)
    background.add(bright_star)

    #세로 창틀 만들기
    vertical = Path(Point(143, 65), Point(143, 165))
    vertical.setBorderColor((99, 67, 45))
    vertical.setBorderWidth(6)
    vertical.setDepth(68)
    background.add(vertical)

    #가로 창틀 만들기
    horizontal = Path(Point(78, 115), Point(208, 115))
    horizontal.setBorderColor((99, 67, 45))
    horizontal.setBorderWidth(6)
    horizontal.setDepth(68)
    background.add(horizontal)

    #등불의 틀 만들기
    lantern = Rectangle(34, 49, Point(810, 118.5))
    lantern.setFillColor((108, 75, 42))
    lantern.setBorderColor((108, 75, 42))
    lantern.setDepth(60)
    background.add(lantern)

    #등불 안쪽의 빛 만들기
    light = Rectangle(24, 34, Point(810, 117))
    light.setFillColor((255, 219, 121))
    light.setBorderColor((255, 219, 121))
    light.setDepth(59)
    background.add(light)

    #등불의 불꽃 만들기
    flame = Ellipse(10, 22, Point(810, 119))
    flame.setFillColor("LightYellow")
    flame.setBorderColor("LightYellow")
    flame.setDepth(58)
    background.add(flame)

    #등불의 손잡이 만들기
    handle = Path(Point(805, 94),
                  Point(805, 85),
                  Point(810, 81),
                  Point(815, 85),
                  Point(815, 94))
    handle.setBorderColor((108, 75, 42))
    handle.setBorderWidth(4)
    handle.setDepth(59)
    background.add(handle)

    #구유 아래의 깔개 만들기
    mat = Rectangle(230, 30, Point(745, 270))
    mat.setFillColor((173, 146, 102))
    mat.setBorderColor((173, 146, 102))
    mat.setDepth(50)
    background.add(mat)

    #깔개의 장식 무늬 만들기
    for y in [260, 280]:
        line = Path(Point(640, y), Point(850, y))
        line.setBorderColor((210, 182, 135))
        line.setBorderWidth(2)
        line.setDepth(49)
        background.add(line)

    #구유를 만들어 실내 배경에 추가하기
    manger = create_manger()
    manger.setDepth(40)
    background.add(manger)

    #배경이 등장인물 뒤에 위치하도록 깊이 설정하기
    background.setDepth(100)

    return background


#장면 3의 집 내부 배경을 화면에 표시하는 함수
def main3():
    canvas = Canvas(1000, 300)
    canvas.setTitle("The Journey of the Three Wise Men")

    background = create_house_interior()
    canvas.add(background)


#각 장면을 순서대로 별도의 창에 표시하기
#한 장면만 확인하려면 나머지 두 호출문 앞에 #을 붙이면 됨
main1()
main2()
main3()
```




# 서연
① 동방박사 3명
- 동방박사 1: 왕관 또는 터번, 긴 옷
- 동방박사 2: 다른 색상의 옷과 머리 장식
- 동방박사 3: 또 다른 색상의 옷과 머리 장식
- 세 인물의 외형과 크기를 구분
- 각 인물이 선물을 들고 있는 모습

② 아기 예수와 가족
- 아기 예수: 구유에 누워 있는 모습
- 마리아: 아기 예수 옆에 앉아 있는 모습
- 요셉: 가족 곁에 서 있거나 앉아 있는 모습

③ 인물의 세부 표현
- 얼굴, 눈, 코, 입
- 머리카락과 수염
- 옷과 신발
- 왕관, 터번 등 액세서리

④ 동작을 위한 인물 표현
- 동방박사 기본 자세
- 동방박사 인사 자세(고개를 숙인 모습)
- 선물을 내려놓는 모습
- 마리아와 요셉의 기본 자세


# 예슬
① 전체 코드 통합
- 이주형의 배경 및 사물 코드 취합
- 최서연의 인물 코드 취합
- 각 함수의 이름과 매개변수 확인
- 배경과 인물의 위치 조정
- 전체 코드 실행 및 오류 수정

② Scene 1. 별을 따라가는 동방박사
- 별이 반짝이는 효과
- 동방박사 3명이 오른쪽으로 이동
- 낙타가 있다면 낙타도 함께 이동
- 별이 이동 방향을 안내하는 연출

③ Scene 2. 집을 발견하다
- 멀리 있던 집이 점차 가까워지는 효과
- 동방박사들이 집 앞에 도착
- 이동을 멈추고 집을 바라보는 연출

④ Scene 3. 집에 들어가다
- 문이 열리는 효과
- 동방박사들이 집 안으로 이동
- 실내 배경으로 자연스럽게 전환
- 아기 예수와 가족이 등장하는 연출

⑤ Scene 4. 가족에게 인사하다
- 동방박사들이 아기 예수 앞으로 이동
- 선물을 내려놓는 연출
- 동방박사들이 고개를 숙여 인사
- 마지막 장면을 잠시 유지하며 애니메이션 종료
