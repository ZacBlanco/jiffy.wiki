# Jiffy

Jiffy is guaranteed to be one of the quickest ways to get a Jetty Web Server up and running.

## Jiffy Quickstart

Getting a jiffy server up and running in less than 60 seconds


```java

JiffyServer app = new JiffyServer(7070);

app.addResource(new Resource("/home", new BasicRequestHandler() {
      @Override
      protected void get(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        res.getWriter().write("Hello World!");
      }
    }));
    
app.start();

```

Simple as that! Start serving your webpages with under 10 lines of code!

Jiffy makes it easy to add and manipulate content on your webpage with simple handler methods that are called every time someone  requests a resource from your server.