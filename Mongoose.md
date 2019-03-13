* call prototype function
Post.find({}).sort('test').exec(function(err, docs) { ... });
Post.find({}).sort([['date', -1]]).exec(function(err, docs) { ... });
Post.find({}).sort({test: 1}).exec(function(err, docs) { ... });
Post.find({}, null, {sort: {date: 1}}, function(err, docs) { ... });

* save not working, let follow me:
  item.markModified('shop_list');
  item.save(function(err, data){});

* push a field array in item
var objFriends = { fname:"fname",lname:"lname",surname:"surname" };
Friend.findOneAndUpdate(
   { _id: req.body.id }, 
   { $push: { friends: objFriends  } },
  function (error, success) {
        if (error) {
            console.log(error);
        } else {
            console.log(success);
        }
    });
)

* update a field in array of item

   1. Service.update({'_id': req.params.service_id, 'shop._id': req.body.shop_id}, {$set: {"items.$.name": "yourValue","items.$.value": "yourvalue"}})
   2. ParkingPlace.findOneAndUpdate({
            '_id': req.params.service_id,
            'branch_list': {
                $elemMatch: {
                    'shop_id': req.body.shop_id
                }
            }
        }, {
            $set: {
                'branch_list.$.qty': req.body.value
            }
        }, {
            new: true
        }, function (err, service) {
            if (err) {
                res.json(err);
            } else {
                res.json(service);
            }
        });
     3.update multi
    Model.update({
        _id : { $in : ids}
    }, {
        $set: {deletion_indicator: constants.N}
    }, {
        multi : true
    }, function(err, result) {
        if (err) {
            console.log(err);
        } else {
            console.log(result);
        }
    });
    4. forEach
       Device.find(function(err, devices) {
            devices.forEach(function(device) {
                 device.cid = '';
                 device.save();
            });
       });
    5. 
       Service_store.findOne({_id: req.body.service_store.id}, function(error, ser_get){
            var set = {};

            if(ser_get)
                set['qty_inventory'] = ser_get.qty_inventory*1 + req.body.service_store.qty_inventory*1;
            
            Service_store.findOneAndUpdate({ _id: req.body.service_store.id },
                {$set: set},
                function(error, service_store){
                    if(error){
                        res.json(error);
                    }else{
                        res.json(service_store);
                    }
                });
        });

    6. find multi condition:
        Store.find({region: "NA",sector:"Some Sector"}, function (err, stores) {})
* increasing attribute up to number
    Model.findOneAndUpdate({ _id: res._id }, { $inc: { views: 1 } }, {new: true },function(err, response) {
         if (err) {
            callback(err);
         } else {
            callback(response);
         }
===========================================================2019/02/19 find with sort and limit
Room.find({}, null, {sort: {date: -1}, limit: 30}, function(err, docs) { ... });
=======================================================2019/02/23 update object in array of a document
Service.findOneAndUpdate(
        {
            code: reqService.code, 
            "branch_list.shop_id": shopId
        }, 
        { $inc: { "branch_list.$.sell": -reqQty } }, 
        {}, 
        function(error, ser_get){
            if(error){
                res.json(error);
            }else{
                res.json(ser_get);
            }
        });
===================================================================20190307 update field in array
app.post('/api/update_bill_action', function(req, res) {
        Room.findOne({_id: req.body.id}, function(error, room){
            if(error){
                res.json(error);
            }
            else if(room == null){
                res.json('no such sevice!')
            }
            else{
                room.bill.forEach(function (service, index) {
                    service.action = 'finish';
                    room.markModified('bill.' + index);
                });
                room.save( function(error, data){
                    if(error){
                        res.json(error);
                    }
                    res.json(data);
                });
            }
        });
    });
====================================================================2019/03/10 sort, skip, limit
var queries = req.query.data;
        var pageNumber = parseInt(req.query.pageNumber);
        var limit = parseInt(req.query.limit);
        Service.find(queries, null, {sort: {create: -1}, limit: limit, skip: pageNumber*limit}, function(err, services) {
            // if there is an error retrieving, send the error. nothing after res.send(err) will execute
            if (err){
                res.send(err)
            }else {
                res.json(services);
            }
        });
=============================================================2019/03/14 aggregate
var dataFilter = [
        { "$project": {
            name : 1,
            _id : 1,
            create : 1,
            name : 1,
            img : 1,
            code : 1,
            price : 1,
            price_mua : 1,
            price_chiphi : 1,
            price_von : 1,
            price_si : 1,
            qty : 1,
            sell : 1,
            sell_tam : 1,
            ncs : 1,
            supplier: 1,
            category : 1,
            status : 1,
            date_expire : 1,
            unit : 1,
            qty_inventory: { "$subtract": [ "$qty", "$sell" ] }
        }},
        { "$match": { "qty_inventory": { "$gt": 10 } }},
        ];
Model.aggregate(dataFilter, function (err, tests){
});