Use egyptian brackets.

    // good
    function example() {
        for(var i = 1; i <= 100; i++) {
            if(i % 3 == 0) {
                console.log(i)
            }
        }
    }
    
    // bad
    function example()
    {
        for(var i = 1; i <= 100; i++)
        {
            if(i % 3 == 0)
            {
                console.log(i)
            }
        }
    }

Use four spaces, not tabs or two spaces.

    // good
    function example() {
        for(var i = 1; i <= 100; i++) {
            if(i % 3 == 0) {
                console.log(i)
            }
        }
    }
    
    // bad
    function example() {
      for(var i = 1; i <= 100; i++) {
        if(i % 3 == 0) {
          console.log(i)
        }
      }
    }
