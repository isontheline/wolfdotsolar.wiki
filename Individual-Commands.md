# Crop Sun Pictures
```
docker run --rm -v /folder/with/sun/pictures/:/imgs isontheline/wolfdotsolar:latest crop_sun /imgs/*.JPG
```

# Stack Sun Pictures
```
docker run --rm -v /folder/with/sun/pictures/wolfdotsolar/:/imgs isontheline/wolfdotsolar:latest auto_stack /imgs/ /imgs/stack.png --method ECC
```

# Unsharp Sun Pictures
```
docker run --rm -v /folder/with/sun/pictures/wolfdotsolar/:/imgs isontheline/wolfdotsolar:latest unsharp /imgs/stack.png --amount=3 --sigma=3 --radius=100
```