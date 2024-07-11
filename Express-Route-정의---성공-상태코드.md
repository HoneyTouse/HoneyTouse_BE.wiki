**Express Route 정의**
- app.method(path, handler)
- method : HTTP 메소드 이름
- path : 엔드포인트 경로
- handler : 리퀘스트 로직을 처리하고 리스폰스를 돌려주는 함수, req, res

**Express**
- 기본적으로 200 HTTP 상태코드를 반환함.
- 이외의 것들은 status 또는 statusCode로 개발자가 직접 지정
ex) res.status(404).send({ message: "Cannot find given id." }); 

**NestJS**
- 기본적으로 200(POST 요청일 때는 201) HTTP 상태코드를 반환함.
- 만약 직접 상태코드를 지정하고 싶은 경우 컨트롤러에 @HttpCode()로 지정하기
ex)
    @Delete(':id')
    @HttpCode(204)
    remove(@Param('id') id) { }