## go 포르젝트 초기화

### GOPATH에 패키지 설치

```
go install github.com/gin-gonic/gin@latest
```

### 현재 폴더에 패키지 설치

```
go get github.com/gin-gonic/gin@v1.10.0 또는
go get github.com/gin-gonic/gin@latest
```

### go.mod 생성

```
go mod init gin
```

### go.sum생성

```
go mod download github.com/gin-gonic/gin
```


