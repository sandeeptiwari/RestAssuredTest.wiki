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

### Q.
How can I check with rest-assured (2.4.0) if the response json is an empty list?

Given the response [] (with header content-type=application/json) I tried:

.body(Matchers.emptyArray()) // expected: an empty array, actual: []
.body("/", Matchers.emptyArray()) // invalid expression /
.body(".", Matchers.emptyArray()) // invalid expression .

### Ans.

.body("", Matchers.hasSize(0))
or

.body("$", Matchers.hasSize(0))
or

.body("isEmpty()", Matchers.is(true))
