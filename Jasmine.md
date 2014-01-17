[Cheat sheet](http://blog.bandzarewicz.com/blog/2012/03/08/jasmine-cheat-sheet/)

* `xit`/`xdescribe` - will disable this tests/suite during the next run.
* `ddescribe` - will run only this suite, ignoring others.
* `iit` - will run only this test, ignoring other tests and suites.

## Async tests

http://jsfiddle.net/eitanp461/vjJmY/
http://lostechies.com/derickbailey/2012/08/18/jasmine-async-making-asynchronous-testing-with-jasmine-suck-less/

## Angular specific

### Promise

    describe("with error", function() {
      var errorResponse;
      var errorMessage = "Unable to update rating (doc not found)";

      beforeEach(function() {
        // Error response when document is not found
        errorResponse = {
          "ok": false,
          "message": errorMessage
        };
        $httpBackend.expectGET(
          /ratingtype=star/
        ).respond(errorResponse);
      });

      it("returns a rejected promise", function() {
        service.add(docId, value).then(null, function(msg) {
          expect(msg).toEqual("Error in rating: " + errorMessage);
        });
      });
    });