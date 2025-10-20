# Defining Custom Coatings

Polarization aberrations are a consequence of two things: angle of incidence, and coating formula. The Optical Designers will specify the angle of incidence on mirrors in order to deliver the "best" performing optical system, but the coating is often a degree of freedom we can use to control polarization. 

In this how-to, we will learn how to define coatings in hwo_pol so that they are reflected in the Jones Pupil calculation.

`hwo_pol` defines coatings in a `.json` format so they can be easily read and distrubuted. Here we show the "XeLiF.json" coating as an example.

```json
{
    "name": "XeLiF",
    "Optics":"OTA",
    "Recipe": [
        {
            "material": "XeLiF",
            "thickness_nm": 23
        },
        {
            "material": "F3",
            "thickness_nm": 3
        },
        {
            "material": "Aluminum",
            "thickness_nm": 65
        }

    ]
}
```

Each coating json file must include a "name" keyword, and a "Recipe" keyword. The recipe follows the following format:

```json
"Recipe":[
    {"material": "layer", "thickness_nm": 99}
]
```

Where "layer" is the name of a coating file in the Coating Data directory, and "thickness_nm" is the physical thickness of the layer (i.e., not a phase thickness) in nanometers.