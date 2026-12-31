<!--
SPDX-FileCopyrightText: 2026 Bentley Systems, Incorporated

SPDX-License-Identifier: CC-BY-4.0
-->

# EXT\_georeference

## Contributors

- Sean Lilley, Cesium
- Andreas Plesch, Earthstruct
- Marco Hutter, Cesium
- Adam Morris, Cesium
- Safwat Halaby

## Status

Draft

## Dependencies

Written against the glTF 2.1 spec.

## Optional

This extension is optional, meaning it should be placed in the glTF root's `extensionsUsed` list, but not in the `extensionsRequired` list.

## Overview

This extension georeferences a node to the provided geographic coordinates.

```json
{
  "extensions": {
    "EXT_georeference": {
      "longitude": -75.15836368768382,
      "latitude": 39.95090650840344,
      "height": -21.668226434267066
    }
  },
  "mesh": 0
}
```

`longitude` and `latitude` are specified in degrees, and `height` is specified in meters above (or below) the ellipsoid.

By default, `longitude`, `latitude`, and `height` are specified in the WGS84 geographic coordinate reference system ([EPSG:4979](https://epsg.org/crs_4979/WGS-84.html)), and the resulting global coordinate reference system is WGS84 ECEF ([EPSG:4978](https://epsg.org/crs_4978/WGS-84.html)).

An alternative coordinate reference system may be defined for the asset using the [`EXT_geospatial_crs`](../EXT_geospatial_crs/README.md) extension. In that case, `longitude`, `latitude`, and `height` are geographic coordinates on the ellipsoid of the provided coordinate reference system instead of the WGS84 ellipsoid, and the node's local coordinates are transformed into that coordinate reference system.

> [!WARNING]
>
> When used in a 3D Tiles 2.0 compliant tileset, the coordinate system provided by [`EXT_geospatial_crs`](../EXT_geospatial_crs/README.md) **MUST** be a geocentric (planetocentric) coordinate system. See the section titled [Coordinate Reference System](../3DTILES_tileset/README.md#coordinate-reference-system-crs) in the [`3DTILES_tileset`](../3DTILES_tileset/README.md) extension for more information.

The extension is most useful when implementations use it to apply an additional transform on the node (see [Transformation Order](./README.md#transformation-order)). Applying this transform converts the node's local coordinates into the global coordinate reference system.

This transform georeferences a node by attaching the local coordinate origin to the provided geospatial location by a translation, and rotating around the local origin to align the local coordinate system axes with the tangent plane on the selected ellipsoid at the specified location (see figure). The tangent plane uses the [geodetic normal](https://github.com/CesiumGS/community/blob/main/GeospatialGuide/README.md#whats-the-difference-between-geocentric-and-geodetic-latitude), not the geocentric normal.

This extension applies a rotation which has the following results:

- The `-x` axis (local right) faces east
- The `+y` axis (local up) faces up (normal to the tangent plane)
- The `+z` axis (local forward) faces north

> ![](./figures/enu-xyz.png)
> Alignment of local coordinates (right) to tangent plane of ellipsoid (left).

## Transformation Order

The georeference transform is applied **after** the node's glTF transform (`translation`, `rotation`, `scale`, or `matrix`).

> [!NOTE]
>
> `EXT_georeference` is intended to transform a node from a local coordinate system into the global coordinate system. Nesting `EXT_georeference` on a descendant of an already georeferenced node (including across external assets) is not meaningful, and implementations are free to ignore nested `EXT_georeference` declarations.

In the following example, the node has a local 20° heading encoded in its glTF `rotation` property that is applied before the georeference transform.

### Example: Node without 20° heading

> ![](./figures/plane.jpg)
>
> The node of the aircraft heading 0°

```json
{
  "extensions": {
    "EXT_georeference": {
      "longitude": -75.15836368768382,
      "latitude": 39.95090650840344,
      "height": -21.668226434267066
    }
  },
  "mesh": 0
}
```


### Example: Node with 20° heading

> ![](./figures/plane-heading.jpg)
>
> The node of the aircraft rotated clockwise to heading 20°


```json
{
  "extensions": {
    "EXT_georeference": {
      "longitude": -75.15836368768382,
      "latitude": 39.95090650840344,
      "height": -21.668226434267066
    }
  },
  "rotation": [0, -0.173648, 0, 0.984807],
  "mesh": 0
}
```

## Schema

- [node.EXT_georeference.schema.json](schema/node.EXT_georeference.schema.json)
