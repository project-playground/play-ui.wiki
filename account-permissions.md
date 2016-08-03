# 계정 및 권한 설정

## 계정 추가

```
# adduser julio
# adduser chori
# adduser hyejin
...
```

## 그룹 추가

* Playground: playground
* UI-Component Team: ui-comp
* UI-Prototype Team: ui-proto
* Referencing Component Team: ref-comp
* Service Repository Team: serv-repo
* Collaboration Module Team: collabo

```
# groupadd playground
# groupadd ui-comp
# groupadd ui-proto
# groupadd ref-comp
# groupadd serv-repo
# groupadd collabo
```

## 그룹에 사용자 추가

```
# gpasswd -a julio playground
# gpasswd -a chori playground
# gpasswd -a hyejin playground
...

# mkdir /app/public
# chown nobody:playground /app/public
# chmod 775 /app/public
```

Http://webdir.tistory.com/134