# Civil 3D parcel-free site with two crossings

Synthetic drawing for [acadrust #1012](https://github.com/hakanaktt/acadrust/issues/1012).

Civil 3D 2027, Civil API 13.9.0.628, saved the drawing as AC1032. The model space contains one site, two feature lines, and one Civil-generated grading entity. The site has zero parcels. Closing and reopening the exact file reproduced those counts.

- Arc from (0, 0, 1) to (10, 0, 1) with bulge +0.5.
- Line from (-2, -1.5, 1) to (12, -1.5, 1).
- Both editable feature lines are on the same site.

The SHA-256 of parcel-free-double-crossing.dwg is a18528eb1237cf1612ab4a062325a2c9026bb92d97fa2dc03c51ea3a4c72a510.
