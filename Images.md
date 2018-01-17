# Images creates with Actinon

Below are some rendered images together with its corresponding script file and a few comments about their creation. Images were rendered with 10 threads on a 4 Core + HT platform. The render time per image lies within 15 and 45 minutes. The script file is highly commented serving as mini-tutorial to the actinon-language.

## Wine Glass
![Wine Glass](https://raw.githubusercontent.com/johsteffens/actinon/master/image/wine_glass.acn.png)

Script file: [wine_glass.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/wine_glass.acn)

This image was my testbed for developing/implementing transparency, object composition, media transition (here water<->glass) and physically correct light absorption. I also wanted to demonstrate caustics created by transparent media.

## Pyramid
![Pyramid](https://raw.githubusercontent.com/johsteffens/actinon/master/image/pyramid.acn.png)

Script file: [pyramid.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/pyramid.acn)

This happens to light traversing many objects with frequent reflections and refractions? The picture shows 35 slightly colored glass marbles 30 of which stacked to form a pyramid. The scene has little ambient light and one strong light source located outside the field of view but visible in the specular reflections on the marbles. This image was a testbed for speed optimizing path tracing.

## Diamond
![Diamond](https://raw.githubusercontent.com/johsteffens/actinon/master/image/diamond.acn.png)

Script file: [diamond.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/diamond.acn)

Care about some glamour? The physical properties of a diamond are actually an easy matter for Actinon: _Uncolored transparency with refractive index of 2.42_. An inside-object-composition with 57 planes and one sphere was used to approximate the _Old European Cut_. 

Finding a proper pose and light for getting it to glitter was the tricky part. I eventually gave up on that and composed instead a nice golden stand. This picture shows many features of the renderer: Fresnel reflection, Fresnel refraction, chromatic reflection, diffuse reflection, caustics, etc.


