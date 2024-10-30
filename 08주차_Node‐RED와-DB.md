# 목차
* DB
* 실습
  * 
* 후기

# 1. DB


# 2. 실습
## 2.1. mysql 실행하기

1. Maria DB 설치
```sudo apt-get install mariadb-server```

2. mysql 시비스 시작
```sudo service mysql start```
```sudo service mysql status```

3. root 로그인
```sudo mysql -u root -p```

## 2.2. DB 생성과 로그인 유저 생성 및 권한 부여하기
1. DB 생성
```create database raspi_dht11```
```character set utf8 collate utf8_general_ci;```

2. DB 접속
```use raspi_dht11(DB명)```

![스크린샷 2024-10-30 212550](https://github.com/user-attachments/assets/fd675913-0552-4828-ab77-7f3ec8a83adf)

3. 테이블 생성
```bash
create table coolect_data(
    sensor varchar(30) not null,
    collect_time datetime not null,
    temp_c float,
    temp_f float,
    humidity float);
```

![스크린샷 2024-10-30 212920](https://github.com/user-attachments/assets/8fd5ca61-f843-4fdd-b73d-0c57f74bebd6)

```show tables;``` 로 테이블 생성 확인이 가능하다. 

![스크린샷 2024-10-30 213019](https://github.com/user-attachments/assets/57c4e280-c7a6-4223-bdd2-13ead28ea202)

4. 유저 생성
```create user '[RASPI_USER]'@'%' identified by '[PASSWORD]';```

5. 생성한 유저에 DB의 모든 권한 부여
```bash
grant all privileges on raspi_dht11.* to '[RASPI_USER]'@'%';
```

6. 생성한 유저로 로그인
```sudo mysql -u [RASPI_USER] -p```

7. DB 접속 확인
```use raspi_dht11```

![스크린샷 2024-10-30 215433](https://github.com/user-attachments/assets/9f867ffa-709e-47bc-b2f6-aa2f4eaf4ac6)




















# 후기
 

