Silica includes publish & subscribe events, allowing for easy communication across controller scopes.

Publish:

```
Silica.pub("Event_Name","event_data");
```

Subscribe:

```
Silica.sub("Event_Name",(data) => {
  console.log("Event data:", data);
});
```