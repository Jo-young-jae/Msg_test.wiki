------------ 테이블 

create table message(
        id number primary key,
        name varchar(20) not null,
        msg_info varchar(1000) not null
      );

------------- 시컨스 , 순번
      create sequence message_seq
      start with 1
      increment by 1
      nomaxvalue
      nocache;
