Question 1:

The drones initial location is:
- SVG: x = 654.2679193096627, y = 381.60576580742617
- OSM: longitude = 13.21008, latitude = 55.71106

Question 2:

I get "The method is not allowed for the requested URL."
The /drone route is only POST request, but typing /drone in the URL sends
a get request therefor it's denied


Question 3:
In line 25 in index.html //socket.emit('get_location');
It calls the function in build.py to run and send the data, its a while
loop that never stops and keeps sending data every 0.01 seconds

Question 4:
1/10000 degrees

