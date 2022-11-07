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