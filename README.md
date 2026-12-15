# web-1

Docker Compose로 구성한 nginx + php 8.6-fpm + MariaDB 개인 웹 서버입니다. Let's Encrypt(Certbot)를 이용한 SSL 설치를 할 수 있습니다.
```
# 디렉토리
docker
ㄴcertbot
ㄴㄴconf
ㄴㄴwww
ㄴnginx
ㄴㄴtemplates
ㄴㄴㄴdefault.conf.template
ㄴphp
ㄴㄴDockerfile
src
ㄴindex.php       # 웹 루트
.env.example
composer.json
docker-compose.yml
```
## 설치 가이드

```
# 1. 저장소 다운로드
git clone https://github.com/xeoa0516/nginx-php86-maria-docker.git
cd nginx-php86-maria-docker
```

```
2. .env.example -> .env로 복제 후 사용자에게 맞게 수정
DOMAIN=changeme
DB_ROOT_PASSWORD=changeme
DB_NAME=changeme
DB_USER=changeme
DB_PASSWORD=changeme
```

```
3. SSL 인증서 발급
example.com, *.example.com -> 자신의 도메인으로 변경
테스트 명령어
docker compose run --rm certbot certonly --manual --preferred-challenges dns -d example.com -d "*.example.com" --dry-run
실전 명령어
docker compose run --rm certbot certonly --manual --preferred-challenges dns -d example.com -d "*.example.com"
```

```
4. 도커 실행
docker compose up -d --build
```

## 버그 및 추가 건의 사항 -> [Issues](https://github.com/xeoa0516/nginx-php84-maria-docker/issues)
## 코드 구현이 되어 있고, 적용이 되었으면 좋은 기능 -> [Pull Requests](https://github.com/xeoa0516/nginx-php84-maria-docker/pulls)
