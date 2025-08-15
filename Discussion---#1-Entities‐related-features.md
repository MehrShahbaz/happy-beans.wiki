# Entities-related features

- Role: Member
    - register
        - class `User`
        - enum class `Role`
    - login
    - leave `Review`
- Role: Restaurant Owner
    - login
    - create `Restaurant Owner`
    - create (multiple/single) `Restaurant`
        - option 1: Admin create one dummy `restaurant` automatically, restaurant owner can `update/patch` it
        - option 2: restaurant owner can register `restaurant`
    - send request: create/update `Dish`
- Role: Admin
    - create `admin`
    - create `restaurant owner`