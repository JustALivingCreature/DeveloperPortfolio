# REST API Interaction Summary

## 1. What is a REST API?
A REST (Representational State Transfer) API is an architectural interface that allows software applications to communicate over standard HTTP protocols. Clients send requests using HTTP methods (GET, POST, PUT, DELETE) to specific resource URLs (endpoints), and the server returns structured data—most commonly in JSON format.

## 2. HTTP Status Codes Observed
* 200 OK: Indicates that the HTTP GET request succeeded and the server returned the requested JSON payload (observed when querying [https://api.github.com/users/JustALivingCreature](https://api.github.com/users/JustALivingCreature) and [https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)).
* 404 Not Found: Indicates that the server could not locate the requested endpoint or resource (for example, querying a non-existent GitHub username or invalid post ID).

## 3. jq Filter Breakdown
Command executed: cat API/github_profile.json | jq "{name:.name, repos:.public_repos, followers:.followers, joined:.created_at}"
* { ... }: Constructs a new JSON object containing only the selected key-value pairs.
* name:.name: Extracts the .name field from the raw GitHub JSON response and maps it to name.
* repos:.public_repos: Extracts the integer count of public repositories (.public_repos) and renames the key to repos.
* followers:.followers: Extracts the user follower count from .followers.
* joined:.created_at: Extracts the ISO-8601 account creation timestamp from .created_at and labels it joined.
