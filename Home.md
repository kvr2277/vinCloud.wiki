npm i sequelize-auto --save-dev
npm i sequelize mysql2 --save
sequelize-auto -o "./models" -d dbname -h dbhost -u username -p 3306 -x password -e mysql -C
