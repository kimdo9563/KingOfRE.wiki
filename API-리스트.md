
# API 리스트

## ● Room & UI

## ** 꼭 정해진 위치에 방을 생성해주세요. /* Initialize Room & Value Setting */ 주석 부분 하단 아래에 선언되어야 합니다. **


### 1. Create Room

**기존의 방식과 같음** <br>

eg)
`_1st_floor_one = game.createRoom("_1st_floor_one", "background.png");`

**추가로, 해당 방의 상단에 라이프와 소지금이 보이길 원한다면, room_list 배열에 방 이름을 추가해줘야 합니다.**

### 2. Create arrow 

`room_name.left_arrow(or right_arrow) = new arrow(room_name, "left_arrow(or right_arrow)", go_to_room, width, x_loc, y_loc);`

eg) 
`_1st_floor_one.right_arrow = new arrow(_1st_floor_one, "right_arrow", _1st_floor_two, 80, 1000, 200)`

=> 1층의 첫번째 방에, 오른쪽 화살표를 만들고, 이것을 클릭하면 1층의 2번째 방으로 이동합니다. (80크기, (x,y) = 1000, 200)

### 3. Create Elevator 
**예시 참조**<br>

eg)
`_2nd_floor_one.elevator = new obj(_2nd_floor_one, "elevator", "_elevator.png", 100, 1200, 360)`

=> 2층의 첫번째 방에, 엘리베이터로 연결되는 객체 만들기

## ● Object

## **!! 주의 !! <br> new 키워드를 이용해 객체를 할당할 때는, onClick()를 제외한 메소드(lock, hide 등)를 이용할 때는, room.name.obj.lock()과 같은 형식으로, 가운데 .obj를 붙여줘야 합니다. <br><br>**
 

### 1. Create empty_box

`room_name.name = new empty_box(room_name, "name", width, x_loc, y_loc, show(or go to)_room`

eg)
`_elevator_button._2nd_floor = new empty_box(_elevator_button, "_2nd_floor", 60, 700, 500, _2nd_floor_one)`

=> 엘리베이터의 버튼을 예시로, 2층의 버튼을 누르면, 실제로는 UI 위에 빈 박스가 생성되고, 클릭 시 2층으로 이동

### 2. Add Quest

    var quest_list = {
        1: {
            "name": "quest1",
            "object": _2nd_floor_one.test_item.obj,
            "description": "test description",
            "flag": 0
        },
        2: {
            "name": "quest2",
            "object" : undefined,
            "description": "test description",
            "flag": 0
        }

**=> 코드 제일 하단에 선언된 quest_list 변수에 JSON 형식으로 퀘스트 내용을 추가하며, 이때 추가된 순서에 따라 퀘스트 순서도 결정**



## ● Player (라이프, 소지금 등)

### 1. Change Life

`Player.life_change(int)`

eg)

    _1st_floor_one.zombie = new zombie(_1st_floor_one, "zombie", "zombie.png", 200, 1000, 500);
    _1st_floor_one.zombie.onClick = function() { Player.life_change(-10)}

=> 1층 첫번째 방에 좀비를 생성한 후, 해당 zombie를 클릭할 때마다, **플레이어 라이프 10씩 감소**

### 2. Change Money

`Player.money_change(int)`

eg)

     _1st_floor_one.zombie = new zombie(_1st_floor_one, "zombie", "zombie.png", 200, 1000, 500);
     _1st_floor_one.zombie.onClick = function() { Player.life_change(-10)}

=> 1층 첫번째 방에 좀비를 생성한 후, 해당 zombie를 클릭할 때마다, **플레이어 소지금 10씩 감소**
