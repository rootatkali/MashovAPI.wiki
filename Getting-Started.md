This is a simple guide to help you get started with MashovAPI. It is written in Java, but any JVM language can be used.

# Installing
MashovAPI is available on Bintray's `jcenter` repo. You can find the current version by looking in the main page.

# Using
First, import the following packages:

```java
import de.faceco.mashovapi.*;
import de.faceco.mashovapi.components.*;
```

Then, you can initialize your API:

```java
API api = API.getInstance(); // The Mashov API is a singleton object.
```

After initialization, you should select a school. If you know your school ID, use:

```java
int schoolId = 000000;
api.fetchSchool(schoolId);
```

Or alternatively, you can get the entire list of schools and select one on your own:

```java
School[] schools = api.getAllSchools();
// ...
api.setSchool(schools[i]);
```

Now you can log in using your credentials:

```java
int year = 2020;
String user = "username";
String pass = "password";
LoginResponse lr = api.login(year, user, pass);
LoginInfo li;
if (lr instanceof LoginInfo) {
  li = (LoginInfo) lr;
} else {
  LoginFailed fail = (LoginFailed) lr;
  System.out.println(fail.getErrorCode());
}