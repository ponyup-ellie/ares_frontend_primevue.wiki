## 로컬에서 vue.js install

- 기준: Vue3 (https://v3.vuejs.org/)

- 로컬환경에 git, npm, node 등 기본적인 것들은 설치 되어있다고 가정하고 진행

- npm 기준으로 진행

- 공홈에서 build tool로 vite 소개하고 있으나, webpack으로 진행

  

1. vue install

   ```
   npm install vue@next
   ```

2. vue cli install

   ```
   npm install -g @vue/cli
   ```

3. webpack init & run

   ```
   vue init webpack {project_name}
   cd {project_name}
   npm install
   npm run dev	// local에서 실행할 경우 localhost로 구동하는 모습 확인 가능
   ```

4. 구동하는 모습 확인 완료 했으면, git repository에 push



## CentOS에서 Deployment

- CentOS Linux release 8.3.2011

  

1. 필요한 것 install

   ```
   # yum install -y git
   # yum install -y nginx
   # yum install -y npm
   ```

2. 적당한 위치에 repository clone 해주기 (저는 /var/www/html 이라고 디렉토리 생성해줬습니다.)

   ```
   # git clone {myproject-repository}
   ```

3. 어플리케이션 빌드

   ```
   # cd {myproject}
   # npm run build
   ```

   빌드 후 dist 디렉토리가 생성된 것을 확인 할 수 있다.

4. Nginx 설정

   원래는 /etc/nginx/conf.d 에 새 .conf 파일 생성해서 설정해줘야 하지만, 오늘은 약식으로 화면을 보는걸 목적으로 했기 때문에 nginx.conf 파일 건드리겠다. 추후에 다시 상세 설정해서 업데이트 하겠다.

   ```
   # cd /etc/nginx
   # vi nginx.conf
   ```

   server{} 안에 있는 root만 주석처리 해주고 location / 안에 위 dist 경로 아래와 같이 설정 해줌

   ```
   server {
       listen       80 default_server;
       listen       [::]:80 default_server;
       server_name  _;
       # root       /usr/share/nginx/html;
       
       # Load configuration files for the default server block.
       include /etc/nginx/default.d/*.conf;
   
       location / {
           root      /var/www/html/ares_front/dist;
           index     index.html index.htm;
       }
   
       error_page 404 /404.html;
           location = /40x.html {
       }
   
       error_page 500 502 503 504 /50x.html;
           location = /50x.html {
       }
   }
   ```

5. 방화벽 port 설정

   80포트 방화벽 설정 풀어주기

   ```
   # firewall-cmd --zone=public --add-port=80/tcp --permanent
   # firewall-cmd --reload
   ```

6. Nginx 서비스 구동

   ```
   # systemctl start nginx
   # systemctl enable nginx
   # systemctl status nginx // 서비스 확인
   ```

7. Nginx 접근 권한 주기

   위까지 다 했는데 403 에러를 만날 수 있다. nginx server에서 root 접근권한이 없어서, 프로젝트가 위치한 디렉토리에 접근하지 못한 것이다. 해당 디렉토리에 시스템 설정 추가 해주기. 아래 경로는 예시일 뿐 본인 프로젝트 경로에 설정해주면 된다.

   ```
   # chcon -R -t httpd_sys_rw_content_t /var/www/html
   ```



## 접속해서 확인하기!



+) 05/13 Vue router 사용 위해서 nginx 설정 변경

```
location / {
	try_files $uri $uri/ @rewrites;
}

location @rewrites {
	rewrite ^(.+)$ /index.html last;
}
```