```
MultiValueMap<String, String> paramArgs;

Map<String, String[]> params = paramArgs.entrySet().stream()
        .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue().stream().toArray(String[]::new)
        )
);
```
