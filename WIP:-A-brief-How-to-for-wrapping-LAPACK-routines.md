SciPy relies on LAPACK/BLAS libraries extensively. Many of the user-facing functions such as eigenvalue computations or matrix factorizations make calls to compiled FORTRAN routines behind the scenes. All these calls are actually handled via NumPy `f2py` module. For user-created functions often `f2py` is smart enough to guess the signature of the wrapped functions but LAPACK routines often need more care since a wrong call could easily end up in a segmentation fault or a crash. 

Here we will try reduce the burden on the uninitiated for wrapping LAPACK functions. This document is meant for absolute starters and most of the very complicated details might be (misre-)presented as simple mechanisms. The goal here is to make function wrapping easier but not explaining `f2py` internals. We refer to the [official `f2py` manual](https://docs.scipy.org/doc/numpy-dev/f2py/) for all details

## A brief `f2py` recap

Let us walkthrough (only!) the parts of `f2py` that we would need. Before anything, you can always find the already-wrapped functions under [`flapack.pyf.src`](https://github.com/scipy/scipy/blob/master/scipy/linalg/flapack.pyf.src) file.

Basically every LAPACK routine has the following structure

    subroutine <some_prefix_inside_pointy_brackets>mycrypticLAPACKname(myarg1,myarg2,...)

        callstatement (*f2py_func)(&pointerlikearg, regulararg, &againpointerlikearg,...)
        callprotoargument char*,int*,...

        The body of the routine

    end subroutine <some_prefix_inside_pointy_brackets>mycrypticLAPACKname

It probably makes more sense to start explaining the `<...>` parts since they make the whole file a bit mysterious to read.

### Looping with angle brackets `<...>`

Most LAPACK routines exist in groups of two or four with the same name differing by their initial prefix. For example, the linear equation solver `?gesvd` exists as `SGESVD`, `DGESVD`, `CGESVD`, and `ZGESVD`. `S,D,C,Z` denote the single float, double float, single complex and double complex respectively. That's the reason why LAPACK routines are commonly referred to `?#####` or `x#####` to denote the whole flavors of the same routine. For certain cases such as hermitian matrices, the routines exist for only `C` and `Z` flavor, similarly other routines only exist for `S` and `D`.

Hence, if we wish to wrap the four `?GESVD` routines, we have to write four separate code blocks as given above. Instead, `f2py` uses a rather unconventional loop trick that performs inplace syntax replacement (reminiscent of C++ templates). If `f2py` parser encounters an angle bracket pair it assumes that internally there is either a comma separated value list `<val1,val2,...>` or a variable defined `<var=val1,val2,...>` or a previously defined variable `<var>`. Then `f2py` will create n-many copies of the same code block each time replacing the angle bracket with its `k`-th value. As an example, suppose we have written this empty code block

    subroutine <a,b,c,d>letter(arg1,arg2,...)

    end subroutine <a,b,c,d>letter

then when compiled, `f2py` will create the following blocks for us 

    subroutine aletter(arg1,arg2,...)

    end subroutine aletter

    subroutine bletter(arg1,arg2,...)

    end subroutine bletter

    subroutine cletter(arg1,arg2,...)

    end subroutine cletter

    subroutine dletter(arg1,arg2,...)

    end subroutine dletter

Note that all angle brackets in one definition need to have same number of values (here four: a, b, c, and d) defined in each routine. Otherwise we get very strange errors from the compiler, hardly ever pointing to this mistake. Thus extra care needs to be put to match the number of values inside the brackets.

Now if we look at the top of `flapack.pyf.src` file we can see these abbreviations that have been used throughout the document: 

    ! Shorthand Notations:
    ! --------------------
    ! <prefix=s,d,c,z>
    ! <prefix2=s,d>
    ! <prefix2c=c,z>
    ! <ftype=real,double precision,complex,double complex>
    ! <ftype2=real,double precision>
    ! <ftype2c=complex,double complex>
    ! <ftypereal=real,double precision,real,double precision>
    ! <ftypecomplex=complex,double complex,\0,\1>
    ! <ctype=float,double,complex_float,complex_double>
    ! <ctype2=float,double>
    ! <ctype2c=complex_float,complex_double>
    ! <ctypereal=float,double,float,double>
    ! <ctypecomplex=complex_float,complex_double,\0,\1>
    ! <wrap2=ws,d>
    ! <wrap2c=wc,z>

These are all used in some wrapper for some LAPACK routine family. You can recognize the top three as we briefly mentioned before and the others will be needed in the body of the wrapper definition. You can also notice the `\0`, `\1` inside the definitions. These basically refer to the 0-indexed argument numbers. As a useless example suppose we wish to define `<myvar=a,b,r,a,k,a,d,a,b,r,a>` we can also use `<myvar=a,b,r,\0,k,\0,d,\0,\1,\2,\0>`. It occasionally cleans up the code if some values are complicated expressions.

It is really important to note that `f2py` parser also processes the comments in the code. As you can see these definitions are actually FORTRAN comments but the parser uses them to define the variables. Therefore the take away message is:  Don't use angle brackets anywhere else than shorthand notations to be on the safe side (see for example [this fix](https://github.com/scipy/scipy/pull/7771))!

Just to recap if we want to define a LAPACK routine with four flavors, we start with 

    subroutine <prefix>gbare(...)

    end subroutine <prefix>gbare

for only floats `<prefix2>` and only complex `<prefix2c>` or your own shorthand.

# Wrapper arguments

Now that we hopefully cleared out that mystery we skip writing `<...>` to each example we provide below. We now refer to 

    subroutine myrout(argone,argtwo,...)

    end subroutine myrout

The `argone, argtwo` are basically the arguments that f2py uses to pass to the FORTRAN routine and possibly manipulate things before passing it. Suppose there is a LAPACK routine `myrout` and it only accepts three arguments `a,b,c`. Even though, the LAPACK routine does not use it, we actually use another variable `x` to do some basic calculations

    subroutine myrout(a,b,c,x)

        callstatement (*f2py_func)(&a,&b,&c)

        integer intent(in):: x
        integer intent(in):: a = 4*x
        integer intent(in):: b = MAX(1,x)
        double 
        integer intent(out):: c

    end subroutine myrout

Ignore those extra lines that we have injected just to make the example believable for a moment. The key point is that even though underlying LAPACK function does not use `x` it has to show up in the wrapper arguments. Hence every variable appears in the wrapper signature.

# Type and Call Specifications

Here again we go through the basic call and type specs that might be needed. Take the previous example

    subroutine myrout(a,b,c,x,n)

        callstatement (*f2py_func)(&a,&b,&c,arr,&n)
        callprotoargument int*,int*,int*,complex_double*,int*

        integer intent(in):: x
        integer intent(in):: a = 4*x
        integer intent(in):: b = MAX(1,x)
        double complex intent(in), dimension(n):: arr
        integer intent(hide),depend(arr):: n=len(arr)
        integer intent(out):: c

    end subroutine myrout

## `callstatement` and `callprotoargument`

Here the `callstatement` describes the way the underlying routine should be called and involves usually &references. There are certain details that requires quite some pass-by-reference / pass-by-pointer introduction thus we'll just touch these issues. If this line is omitted `f2py` would actually try to guess the actual function signature by guessing and it is not always the correct signature. So it is a good practice to actually give a signature manually to keep things transparent. For further details, we refer to the `f2py` documentation. This part requires a bit deeper understanding of C and f2py internals hence we would just give rough guideline which in most cases would be sufficient. For scalars, chars you can refer to them by adding `&` prefix and for all other arrays you just use the variable name as have shown above. If there is a mistake, the compiler often gives an accurate information about the mismatches thus it is relatively easy to catch and fix these.

`callprotoargument` is also the type specifications for the arguments. and all are pointer-to-(int,double etc.) declarations.

One thing to notice that the `callprotoargument` uses the C-like type declarations while the body of the wrapper uses FORTRAN-like declarations (see the first items at each line in the body). Actually this is the reason for the shorthand notations `<ftype>`,`<ctype>` and so on.

## Type declarations in the body




# Testing the wrapped LAPACK routine