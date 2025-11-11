@@ -0,0 +1,7 @@@@ -45,7 +45,9 @@ function getUserData(id) {-   return fetch(`/api/user/${id}`);+   const response = await fetch(`/api/users/${id}`);+   const data = await response.json();+   return data; }
0 
