# API

URL           https://divine-metric.herokuapp.com/api/v1/

# Пример qurl запроса 
curl -X GET http://divine-metric.herokuapp.com/api/v1/pages.json -H 'Authorization: Token 85b34b33e430d9f1dc5fb8e1646f0dbf'

# Available queries:

## model keywords
show all      GET /keywords.json  
show :id      GET /keywords/1.json  
create        POST /keywords.json  
update        PATCH/PUT /keywords/1.json  
destroy       DELETE /keywords/1.json

## model pages
show all      GET /pages.json  
show :id      GET /pages/1.json  
create        POST /pages.json  
update        PATCH/PUT /pages/1.json  
destroy       DELETE /pages/1.json  
show_by_date  GET /pages.json?start_date='DATE_PARAMS1'&end_date='DATE_PARAMS2'  
#### !!! параметры запроса должны быть от начала дня первой даты до конца второй даты   
пример запроса    
`http://sitename.com/api/v1/pages.json?start_date=2018-02-10%2000:00:00&end_date=2018-02-10%2023:59:59`  

## model person_page_rank
show all      GET /person_page_rank.json  
show :id      GET /person_page_rank/1.json  
create        POST /person_page_rank.json  
update        PATCH/PUT /person_page_rank/1.json  
destroy       DELETE /person_page_rank/1.json

## model persons
show all      GET /persons.json  
show :id      GET /persons/1.json  
create        POST /persons.json  
update        PATCH/PUT /persons/1.json  
destroy       DELETE /persons/1.json

## model sites
show all      GET /sites.json  
show :id      GET /sites/1.json  
create        POST /sites.json  
update        PATCH/PUT /sites/1.json  
destroy       DELETE /sites/1.json



