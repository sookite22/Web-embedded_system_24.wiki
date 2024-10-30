# 목차
* DB
* 실습
  * 
* 후기

# 1. DB


# 2. 실습
## 2.1. mysql 실행하기

1. Maria DB 설치
```bash sudo apt-get install maridadb-server```

2. mysql 시비스 시작
```bash sudo service mysql start```
```bash sudo service mysql status```

3. root 로그인
```bash sudo mysql -u root -p```

## 2.2. DB 생성과 로그인 유저 생성 및 권한 부여하기
1. DB 생성
```bash create database raspi_dht11```
```bash character set utf8 collate utf*_general_ci;```

2. DB 접속
```bash use raspi_dht11(DB명)```

3. 테이블 생성
```bash
create table coolect_data(
    sensor varchar(30) not null,
    collect_time datatime not null,
    temp_c float,
    temp_f float,
    humidity float);
```

```bash show tables;``` 로 테이블 생성 확인이 가능하다. 

4. 유저 생성
```bash create user 'raspi_user'@' identified by '1q2w3e4r';```

5. 생성한 유저에 DB의 모든 권한 부여
```bash grant all privileges on raspi_dht11.' to 'raspi_user'@...```

6. 생성한 유저로 로그인 후, DB 접속 확인
```bash sudo mysql -u raspi_user -p```
```bash use raspi_dht11```





















# 후기
 

