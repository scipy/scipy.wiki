This page is to track ideas related to https://github.com/scipy/scipy/issues/18867 which are not actionable now, but may be useful in the future.

---

(@lucascolley) I observed that `differentiate.derivative` is tripped up by a backend not support promotion between floats and integral arrays:

```python
In [37]: f = xp.exp

In [38]: df = xp.exp

In [41]: x = xp.linspace(1, 2, 5, dtype=xp.float64)

In [42]: res = derivative(f, x)
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[42], line 1
----> 1 res = derivative(f, x)

File ~/programming/pint-array/.pixi/envs/dev/lib/python3.13/site-packages/scipy/differentiate/_differentiate.py:403, in derivative(f, x, args, tolerances, maxiter, order, initial_step, step_factor, step_direction, preserve_shape, callback)
    401 hdir = xp.broadcast_to(hdir, shape)
    402 hdir = xp.reshape(hdir, (-1,))
--> 403 hdir = xp.astype(xp_sign(hdir), dtype)
    404 h0 = xp.broadcast_to(h0, shape)
    405 h0 = xp.reshape(h0, (-1,))

File ~/programming/pint-array/.pixi/envs/dev/lib/python3.13/site-packages/scipy/_lib/_array_api.py:468, in xp_sign(x, xp)
    466 sign = xp.where(x > 0, one, sign)
    467 sign = xp.where(x < 0, -one, sign)
--> 468 sign = xp.where(xp.isnan(x), xp.nan*one, sign)
    469 return sign

File ~/programming/pint-array/.pixi/envs/dev/lib/python3.13/site-packages/array_api_strict/_array_object.py:1101, in Array.__rmul__(self, other)
   1097 def __rmul__(self: Array, other: Union[int, float, Array], /) -> Array:
   1098     """
   1099     Performs the operation __rmul__.
   1100     """
-> 1101     other = self._check_allowed_dtypes(other, "numeric", "__rmul__")
   1102     if other is NotImplemented:
   1103         return other

File ~/programming/pint-array/.pixi/envs/dev/lib/python3.13/site-packages/array_api_strict/_array_object.py:203, in Array._check_allowed_dtypes(self, other, dtype_category, op)
    201     raise TypeError(f"Only {dtype_category} dtypes are allowed in {op}")
    202 if isinstance(other, (int, complex, float, bool)):
--> 203     other = self._promote_scalar(other)
    204 elif isinstance(other, Array):
    205     if other.dtype not in _dtype_categories[dtype_category]:

File ~/programming/pint-array/.pixi/envs/dev/lib/python3.13/site-packages/array_api_strict/_array_object.py:271, in Array._promote_scalar(self, scalar)
    269 elif isinstance(scalar, float):
    270     if self.dtype not in _floating_dtypes:
--> 271         raise TypeError(
    272             "Python float scalars can only be promoted with floating-point arrays."
    273         )
    274 elif isinstance(scalar, complex):
    275     if self.dtype not in _complex_floating_dtypes:

TypeError: Python float scalars can only be promoted with floating-point arrays.
```

First guess: maybe we need to add some `dtype` args at https://github.com/scipy/scipy/blob/8f7e4ebea37c5681725f5e5ce0850d0756c89d61/scipy/differentiate/_differentiate.py#L43-L44

---