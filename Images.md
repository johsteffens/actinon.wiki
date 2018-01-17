# Images created with Actinon

Below are some images with corresponding script files and a few comments. Most images were rendered with 10 threads on a 4-core HT platform. The render-time per image lies within 15 and 45 minutes. 

---

## Wine Glass
![Wine Glass](https://raw.githubusercontent.com/johsteffens/actinon/master/image/wine_glass.acn.png)

Script file: [wine_glass.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/wine_glass.acn)

This image was my testbed for solving/implementing object composition, refraction, media transition (here water<->glass) and physically correct light absorption in transparent media. I also wanted to demonstrate caustics. The script file is highly commented, serving as mini-tutorial into the Actinon scripting language.

---

## Pyramid
![Pyramid](https://raw.githubusercontent.com/johsteffens/actinon/master/image/pyramid.acn.png)

Script file: [pyramid.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/pyramid.acn)

This happens to light traversing many objects with frequent reflections and refractions. The picture shows 35 slightly colored glass marbles. 30 are stacked to form a pyramid. The scene has little ambient light and one strong light source located outside the field of view but visible in specular reflections on the marbles. This image was a testbed for speed optimizing path tracing code.

---

## Diamond
![Diamond](https://raw.githubusercontent.com/johsteffens/actinon/master/image/diamond.acn.png)

Script file: [diamond.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/diamond.acn)

Care about some glamour? The physical properties of a diamond are actually an easy matter for Actinon: _Uncolored transparency with refractive index of 2.42_. An inside-composition with 57 planes and one sphere was used to approximate the _Old European Cut_. 

The tricky part was finding a proper pose and light to make it glitter. I eventually gave up on that and composed a nice golden stand instead. This picture demonstrates many features of the ray-tracer: Fresnel reflection, Fresnel refraction, chromatic reflection, diffuse reflection, diffuse shadow, caustics etc.

---

## Caustic of Caustic
![CausicOfCausic](https://raw.githubusercontent.com/johsteffens/actinon/master/image/caustic_of_caustic.acn.png)

Script file: [caustic_of_caustic.acn](https://github.com/johsteffens/actinon/blob/master/src_acn/caustic_of_caustic.acn)

A problem, which cannot be trivially solved by photon-mapping, is caustics induced by other caustics. This is one reason why (for the time being) I've chosen path tracing over photon mapping. Path tracing can compute the effect, provided one allows deep enough recursion.

This picture demonstrates the effect: It shows the arrangement: marble-wall-marble-wall. The first wall is slightly lifted to let light from first-order-caustic pass underneath. The second marble is completely in the shadow and therefore cannot produce a caustic of the light source. The bright area on the second wall is actually a second-order caustic from the first caustic.

Path tracing for higher order caustics is computationally expensive. We keep the effort in reasonable bounds by limiting the path-length and modulating the amount of path samples by light-attenuation at a given recursion-level.
