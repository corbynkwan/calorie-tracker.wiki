## Collections

### Users

```

{

	_id: (id),
	name: String,
	weight: number,
	height: number,
	expectedCalories: number,
	todaysCalories: number,
	log: [
			{
				uuid: uuidv4(),
				time: Date(),
				carbs: number,
				protein: number
			}
		],
	preferences: Object()

}


```

### Sessions

```

{
	token: String,
	userId: ID(),
	expiry: Date()

}


```


### Items

```

{

	name: String,
	thumbnail: String,
	eateryId: String,
	protein: number,
	carbs: number,
	price: number,
	filters: []

}


```

Eatery

```

{

	name: String
	id: String, 
	address: String, 
	startHour: Date(),
	endHour: Date(),
	lat: number,
	lon: number,
	filters: []

}


```