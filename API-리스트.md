
# API 리스트

## ● Room

### 1. Create Room

기존의 방식과 같음
`_1st_floor_one = game.createRoom("_1st_floor_one", "background.png");`

**추가로, room_list 배열 변수에 방 이름을 추가해줘야 합니다.**

## ● Object

### 1. Create Object 

`room_name.obj_name = new ClassType(room, name, image, width, x_loc, y_loc);`

eg) 
`_1st_floor_one.zombie = new zombie(_1st_floor_one, "zombie", "zombie.png", 200, 1000, 500);`

<br>

## ● Player (라이프, 소지금 등)

### 1. Change Life

Life.change(int)

eg)
`zombie.prototype.onClick = function () {
    Life.change(-5)
}`

=> zombie obj를 클릭할 때마다, 플레이어 라이프 5씩 감소

### 2. Change Money

Money.change(int)

eg)
`zombie.prototype.onClick = function () {
    Money.change(-5)
}`

=> Zombie obj를 클릭할 때마다, 플레이어 소지금 5씩 감소
