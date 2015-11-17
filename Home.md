Welcome to the GitHubRepoTest wiki!

## This is a training space for learning GitHub.

![Test image](https://lostechies.com/wp-content/themes/lostechies/images/lostechies_logo

## Hello World!

Code to be isolated is wrapped inside the run() method of a HystrixCommand similar to the following:

```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        return "Hello " + name + "!";
    }
}
```
)