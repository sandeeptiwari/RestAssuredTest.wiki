Welcome to the RestAssuredTest wiki!

### Q. REST Assured - Generic List deserialization?
### Ans. 
    Person[] persons = given().when().get("person/").as(Person[].class);
                            OR
     List<Entity> list = new ArrayList<>();
     list = given()
            .contentType(CONTENT_TYPE)
        .when()
            .get(getRestOperationPath())
        .then()
            .extract().body().as(list.getClass());

### Q.Rest Assured - can't POST with Parameters and Body.
### Ans.
        given().queryParam("name, "value").body(..).when().post(..);
