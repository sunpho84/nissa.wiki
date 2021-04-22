Can we make a structure get aware of whether it is allocated in a `device` or `host` context?

The idea is to make a resource-owning structure allocate automatically the resources on the host or device, depending on the context where the structure is instantiated.

```cpp
  template <bool OnDevice=
#ifdef __CUDA_ARCH__
	    true
#else
	    false
#endif
	    >
  struct CudaAwareStruct
  {
    void bar() const
    {
    }
  };
  
  void test()
  {
    CudaAwareStruct foo;
    
    foo.bar(); //error: a variable declared with an auto type specifier cannot appear in its own initializer
  }
 ```

The code compile with plain C++ compiler, but I get the funny error above when compiling with `nvcc`.

Other test

```cpp
#ifdef __CUDA_ARCH__
  struct CudaAwareStruct
  {
    static constexpr bool IsOnDevice=true;
  };
#else
  struct CudaAwareStruct
  {
    static constexpr bool IsOnDevice=false;
  };
#endif
  
  static_assert(not CudaAwareStruct::IsOnDevice,"Host sees the device version");
```

The code compiles with plain c++ compiler, but the assertion fails when compiling with `nvcc`

