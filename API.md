login api

app.post('/login', function (req, res) {

     console.log(req.body);
    if(req.body.email === "admin@gmail.com" &&
    req.body.password === "12345678") {
        res.send(JSON.stringify('success'));
   } else {
        res.send(JSON.stringify('invalid'));
    }
   })

get api for attendance table
app.get('/', function (req, res){
    res.json(record);
})

search Api

app.get('/search', (req, res) => {
    const filters = req.query;
    const filteredUsers = data.filter(user => {
      let isValid = true;
      for (key in filters) {
        console.log(key, user[key], filters[key]);
        isValid = isValid && user[key] == filters[key];
      }
      return isValid;
    });
    res.send(filteredUsers);
  });







