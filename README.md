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


# ==========================================================
#  동방박사 애니메이션 - 전체 통합 및 움직임 (담당: 예슬)
#
#  - 배경, 사물: team_code.py (팀원 1 코드 반영)
#  - 인물      : team_code.py의 [빈 곳] (팀원 2 코드 미도착)
#
#  표시 규칙
#   [인물정보 필요] : 팀원 2의 인물 코드가 와야 채울 수 있는 곳.
#                    지금은 비워 두었으며(pass), 호출 위치와 타이밍은 정해 둠.
#
#  구조 (Lecture 24 Chicken family 구조를 따름)
#   Animation ─ OutdoorScene  (장면 1, 2 앞부분: 야외)
#             ├ ExteriorScene (장면 2 뒷부분, 3 앞부분: 집 외부)
#             ├ InteriorScene (장면 3 뒷부분, 4: 집 내부)
#             ├ MagiGroup     (동방박사 3명)   [인물정보 필요]
#             └ Family        (아기 예수와 가족) [인물정보 필요]
# ==========================================================
from cs1graphics import *
from team_code import *     # 팀원 코드 (같은 폴더에 team_code.py가 있어야 함)
import time
 
canvas = Canvas(WIDTH, HEIGHT)
canvas.setTitle("The Journey of the Three Wise Men")
 
# ----------------------------------------------------------
#  움직임 관련 상수 (위치는 팀원 1의 배경에 맞춘 값)
# ----------------------------------------------------------
DELAY = 0.03            # 한 프레임 사이의 대기 시간(초). 너무 빠르거나 느리면 조절
 
MAGI_GAP = 60           # 동방박사 사이의 간격 (선두 기준으로 뒤에 60, 120)
 
# 장면 1, 2 (야외): 선두 동방박사의 x
OUT_START_X = 80
OUT_SPEED = 3           # 장면 1의 걷는 속도
APPROACH_SPEED = 2      # 장면 2 앞부분의 걷는 속도
 
# 장면 2, 3 (집 외부): 문(x 465~535) 왼쪽에 멈춤
EXT_START_X = -20       # 화면 왼쪽 밖에서 등장
EXT_STOP_X = 380        # 문 앞에 멈출 위치
EXT_SPEED = 4
 
# 장면 3, 4 (집 내부): 구유(x 665~825) 왼쪽에 멈춤
INT_START_X = -20
INT_STOP_X = 640
INT_SPEED = 4
 
# 집 내부: 가족과 선물의 위치 (구유 오른쪽에 가족, 구유 앞 깔개 위에 선물)
MARY_POS = (870, FEET_Y_INTERIOR)
JOSEPH_POS = (945, FEET_Y_INTERIOR)
GIFT_SPOTS = [(700, 285), (740, 288), (780, 285)]
 
# 동방박사 3명의 겉모습 (옷 색, 머리 장식 색, 머리 장식 종류)
MAGI_LOOKS = [("Purple", "Gold", "crown"),
              ("DarkGreen", "white", "turban"),
              ("DarkRed", "Orange", "turban")]
GIFT_COLORS = ["Gold", "White", "Brown"]    # 황금, 유향, 몰약
 
# 별 반짝임 색 (팀원 1의 안쪽 별빛 색과 더 밝은 색)
STAR_NORMAL = (185, 155, 80)
STAR_BRIGHT = (255, 230, 150)
 
 
# ==========================================================
#  인물 클래스  [인물정보 필요]
# ==========================================================
 
class MagiGroup:
    """동방박사 3명을 묶어서 관리하는 클래스
    [인물정보 필요] 팀원 2의 create_magi()가 도착하면 각 메서드를 채운다.
    지금은 메서드 이름과 역할만 정해 두었고, 장면 코드에서 이미 호출하고 있음."""
 
    def __init__(self):
        self.members = []       # 동방박사 3명의 정보 (아래 TODO 참고)
        self.gifts = []         # 각 동방박사가 든 선물
        # [인물정보 필요]
        # TODO: MAGI_LOOKS를 하나씩 꺼내 create_magi(...)로 3명을 만들고
        #       반환값(layer, upper, leg_front, leg_back)을 self.members에 저장.
        #       create_gift(GIFT_COLORS[i])로 선물을 만들어
        #       upper의 HAND_POS 위치에 붙이고 self.gifts에 저장.
 
    def show(self):
        """3명을 화면에 추가"""
        # [인물정보 필요] TODO: 각 동방박사의 layer를 canvas.add
        pass
 
    def hide(self):
        """3명을 화면에서 제거"""
        # [인물정보 필요] TODO: 각 동방박사의 layer를 canvas.remove
        pass
 
    def place(self, x, y):
        """선두의 발밑이 (x, y)가 되도록 3명을 배치 (나머지는 MAGI_GAP 간격으로 뒤에)"""
        # [인물정보 필요] TODO: 처음 위치를 기억해 두고 move로 이동시키는 방식 등
        pass
 
    def walk(self, dx, i):
        """3명을 오른쪽으로 dx만큼 이동하면서 다리를 흔든다.
        i: 프레임 번호 (다리를 앞뒤로 번갈아 흔드는 데 사용)"""
        # [인물정보 필요] TODO: 각 layer를 move(dx, 0)
        #   + (i // 5) % 2 로 방향을 정해 leg_front, leg_back을 서로 반대로 rotate
        pass
 
    def stop(self):
        """멈추고 다리를 똑바로 되돌린다"""
        # [인물정보 필요] TODO: 다리의 누적 회전 각도를 기억해 두었다가 반대로 rotate
        pass
 
    def bow(self, angle):
        """상체(upper)를 angle만큼 숙인다 (허리 기준 회전)"""
        # [인물정보 필요] TODO: 각 upper.rotate(angle)
        #   (오른쪽을 보고 있으므로 앞으로 숙이는 방향의 부호를 실행해 보며 확인)
        pass
 
    def put_down_gifts(self, spots):
        """들고 있던 선물을 내려놓는다. spots: 선물을 놓을 바닥 위치 3곳"""
        # [인물정보 필요] TODO: upper.remove(gift)로 손에서 떼어 내고
        #   gift를 spots[i] 위치로 옮겨 canvas.add.
        #   (gift는 upper 안에서 HAND_POS만큼 이동해 있었으므로 위치 계산 주의)
        #   팀원 2가 "선물 내려놓는 자세"를 따로 만들면 여기서 사용
        pass
 
 
class Family:
    """아기 예수, 마리아, 요셉을 관리하는 클래스
    [인물정보 필요] 팀원 2의 create_baby/mary/joseph가 도착하면 채운다."""
 
    def __init__(self):
        self.members = []
        # [인물정보 필요]
        # TODO: create_baby()를 BABY_POS, create_mary()를 MARY_POS,
        #       create_joseph()를 JOSEPH_POS로 옮겨 self.members에 저장
 
    def show(self):
        """가족 등장"""
        # [인물정보 필요] TODO: 각 layer를 canvas.add
        #   (등장 연출을 넣는다면: 한 명씩 시간차를 두고 add 등)
        pass
 
    def hide(self):
        # [인물정보 필요] TODO: 각 layer를 canvas.remove
        pass
 
 
# ==========================================================
#  장면(배경) 클래스  - 팀원 1의 배경 함수를 감싸고 배경 움직임을 담당
# ==========================================================
 
class OutdoorScene:
    """야외 배경: 별 반짝임, 별 이동, 멀리 있는 집 다가오기"""
 
    def __init__(self):
        self.background, self.star, self.star_glow, self.far_house = \
            create_outdoor_background()
        self.star.adjustReference(850, 55)  # 회전 기준점을 별의 중심으로 옮김
 
    def show(self):
        canvas.add(self.background)
 
    def hide(self):
        canvas.remove(self.background)
 
    def twinkle(self, i):
        """10 프레임 주기로 별빛을 밝게/원래대로 바꾸고 별을 살짝 흔든다"""
        if i % 10 == 0:
            self.star_glow.setFillColor(STAR_BRIGHT)
            self.star_glow.setBorderColor(STAR_BRIGHT)
            self.star.rotate(8)
        elif i % 10 == 5:
            self.star_glow.setFillColor(STAR_NORMAL)
            self.star_glow.setBorderColor(STAR_NORMAL)
            self.star.rotate(-8)
 
    def move_star(self, dx):
        """별이 길을 안내하도록 옆으로 이동"""
        self.star.move(dx, 0)
 
    def move_house(self, dx):
        """멀리 있던 집이 다가오는 효과 (집이 동방박사 쪽으로 이동)"""
        self.far_house.move(dx, 0)
 
 
class ExteriorScene:
    """집 외부 배경: 문 열림"""
 
    def __init__(self):
        self.background, self.door = create_house_exterior()
 
    def show(self):
        canvas.add(self.background)
 
    def hide(self):
        canvas.remove(self.background)
 
    def open_door(self, dx):
        """문을 옆으로 밀어 연다 (문 뒤의 따뜻한 빛이 드러남)"""
        self.door.move(dx, 0)
 
 
class InteriorScene:
    """집 내부 배경 (구유 포함)"""
 
    def __init__(self):
        self.background = create_house_interior()
 
    def show(self):
        canvas.add(self.background)
 
    def hide(self):
        canvas.remove(self.background)
 
 
# ==========================================================
#  애니메이션 클래스 - 장면 1~4의 진행을 담당
# ==========================================================
 
class Animation:
 
    def __init__(self):
        self.outdoor = OutdoorScene()
        self.exterior = ExteriorScene()
        self.interior = InteriorScene()
        self.magi = MagiGroup()         # [인물정보 필요] 지금은 화면에 나타나지 않음
        self.family = Family()          # [인물정보 필요] 지금은 화면에 나타나지 않음
 
    # ---------- 공통 도구 ----------
 
    def wait_frame(self):
        """한 프레임 쉬기"""
        time.sleep(DELAY)
 
    def show_text(self, message, x, y):
        """흰 말풍선 상자 안에 대사를 띄우고, 나중에 지울 수 있도록 return"""
        bubble = Layer()
        box = Rectangle(len(message) * 10 + 20, 30)
        box.setFillColor("white")
        box.setDepth(10)
        bubble.add(box)
        text = Text(message, 15)
        text.setDepth(5)
        bubble.add(text)
        bubble.move(x, y)
        bubble.setDepth(0)
        canvas.add(bubble)
        return bubble
 
    def hide_text(self, bubble):
        canvas.remove(bubble)
 
    def change_scene(self, old_scene, new_scene, magi_x, magi_y):
        """검은 막이 왼쪽에서 덮었다가 오른쪽으로 걷히며 장면을 바꾼다.
        막이 화면을 덮은 동안 배경을 바꾸고 동방박사를 새 위치에 놓는다."""
        curtain = Rectangle(WIDTH, HEIGHT)
        curtain.setFillColor("black")
        curtain.setDepth(1)
        curtain.move(-WIDTH / 2, HEIGHT / 2)    # 화면 왼쪽 밖에서 시작
        canvas.add(curtain)
 
        for i in range(40):                     # 덮기 (25 x 40 = 1000)
            curtain.move(25, 0)
            self.wait_frame()
 
        old_scene.hide()
        self.magi.hide()
        new_scene.show()
        self.magi.place(magi_x, magi_y)
        self.magi.show()
 
        for i in range(40):                     # 걷기
            curtain.move(25, 0)
            self.wait_frame()
        canvas.remove(curtain)
 
    # ---------- 장면 1. 별을 따라가는 동방박사 ----------
 
    def scene1(self):
        self.outdoor.show()
        self.magi.place(OUT_START_X, FEET_Y_OUTDOOR)
        self.magi.show()
 
        for i in range(100):
            self.outdoor.twinkle(i)             # 별이 반짝임
            self.outdoor.move_star(1)           # 별이 오른쪽으로 길을 안내 (850 -> 950)
            self.magi.walk(OUT_SPEED, i)        # [인물정보 필요] 동방박사 이동
            if i == 20:
                bubble = self.show_text("Look! The star is leading us.", 400, 60)
            elif i == 75:
                self.hide_text(bubble)
            self.wait_frame()
 
    # ---------- 장면 2. 집을 발견하다 ----------
 
    def scene2(self):
        # (1) 야외: 별 아래의 집이 점점 다가옴
        for i in range(80):
            self.outdoor.twinkle(i)
            self.outdoor.move_house(-3)         # 집이 다가옴 (960 -> 720)
            self.outdoor.move_star(-3)          # 별도 집 위에 머물며 함께 이동
            self.magi.walk(APPROACH_SPEED, i)   # [인물정보 필요]
            if i == 30:
                bubble = self.show_text("There is a house under the star!", 400, 60)
            elif i == 75:
                self.hide_text(bubble)
            self.wait_frame()
 
        # (2) 집 외부로 전환 -> 동방박사가 문 앞까지 걸어옴
        self.change_scene(self.outdoor, self.exterior, EXT_START_X, FEET_Y_EXTERIOR)
        steps = (EXT_STOP_X - EXT_START_X) // EXT_SPEED
        for i in range(steps):
            self.magi.walk(EXT_SPEED, i)        # [인물정보 필요]
            self.wait_frame()
 
        # (3) 멈추고 집을 바라봄
        self.magi.stop()                        # [인물정보 필요]
        bubble = self.show_text("We found the place!", 250, 120)
        for i in range(50):
            self.wait_frame()
        self.hide_text(bubble)
 
    # ---------- 장면 3. 집에 들어가다 ----------
 
    def scene3(self):
        # (1) 문이 열림 (왼쪽으로 70 밀림)
        for i in range(35):
            self.exterior.open_door(-2)
            self.wait_frame()
 
        # (2) 동방박사가 문 쪽으로 걸어 들어감
        for i in range(30):
            self.magi.walk(EXT_SPEED, i)        # [인물정보 필요]
            self.wait_frame()
        # [인물정보 필요] TODO: 문 안으로 사라지는 연출이 필요하면
        #   문에 닿은 동방박사부터 한 명씩 canvas.remove 하는 방식 등
 
        # (3) 실내로 전환
        self.change_scene(self.exterior, self.interior, INT_START_X, FEET_Y_INTERIOR)
 
        # (4) 아기 예수와 가족 등장
        self.family.show()                      # [인물정보 필요]
        bubble = self.show_text("Baby Jesus is here!", 450, 60)
        for i in range(50):
            self.wait_frame()
        self.hide_text(bubble)
 
    # ---------- 장면 4. 가족에게 인사하다 ----------
 
    def scene4(self):
        # (1) 아기 예수 앞으로 이동
        steps = (INT_STOP_X - INT_START_X) // INT_SPEED
        for i in range(steps):
            self.magi.walk(INT_SPEED, i)        # [인물정보 필요]
            self.wait_frame()
        self.magi.stop()                        # [인물정보 필요]
 
        # (2) 선물을 내려놓음
        self.magi.put_down_gifts(GIFT_SPOTS)    # [인물정보 필요]
        for i in range(20):
            self.wait_frame()
 
        # (3) 고개 숙여 인사 (3도씩 10번 = 30도)
        for i in range(10):
            self.magi.bow(3)                    # [인물정보 필요]
            self.wait_frame()
 
        # (4) 마지막 장면 유지 후 종료
        bubble = self.show_text("Merry Christmas!", 500, 60)
        for i in range(100):
            self.wait_frame()
 
    def play(self):
        self.scene1()
        self.scene2()
        self.scene3()
        self.scene4()
 
 
def main():
    animation = Animation()
    animation.play()
    canvas.wait()       # 클릭하면 창이 닫힘
    canvas.close()
 
 
main()

