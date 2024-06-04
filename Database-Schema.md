![image](https://github.com/cpeter41/WowCollector/assets/43587287/26652036-e65f-416f-8481-8add39e55ae7)

## Users Table
```
Table users {
  id integer [primary key]
  username varchar
  email varchar
  hashedPass varchar
  imageId integer
}
```
The Users table stores user information, which is used for login. Contains the hashed password instead of the actual one. Also has a profile image ID which is selected from a predefined list.

## Characters Table
```
Table characters {
  id integer [primary key]
  userId integer
  serverSlug varchar
  name varchar
  isPrimary boolean
}

Ref: users.id < characters.userId
```
The Characters table contains information about any characters that a user has. This contains the character's name, the server the character is on, the user that owns this character, and a boolean indicating if the character is the user's "primary" character.

## Achievements Table
```
Table achievements {
  id integer [primary key]
  name varchar
  desc text
  points integer
  imgUrl string
}
```
The Achievements table contains information about every achievement in the game. It has the name of the achievement and its description.

## Character Achievements Join Table
```
Table charAchvmts {
  id integer [primary key]
  charId integer
  achvmtId integer
}

Ref: characters.id < charAchvmts.charId
Ref: achievements.id < charAchvmts.achvmtId
```
The Character Achievements table is a join table that connects characters to achievements. This is used to track which achievements have been obtained by the character, in-game.

## Mounts Table
```
Table mounts {
  id integer [primary key]
  name varchar
  desc text
  imgUrl string
}
```
The Mounts table contains information about every mount in the game. It has the name of the mount and its description.

## Character Mounts Join Table
```
Table charMounts {
  id integer [primary key]
  charId integer
  mountId integer
}

Ref: characters.id < charMounts.charId
Ref: mounts.id < charMounts.mountId
```
The Character Mounts table is a join table that connects characters to their mounts. This is used to track which mounts have been obtained by the character, in-game.