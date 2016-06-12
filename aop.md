uioc内置了aop插件，其基于[uaop](https://github.com/ecomfe/aop)的函数拦截api，提供了够对组件方法进行横向拦截的功能。

在组件配置中通过aopConfig配置项进行aop的相关配置：

```javascript
let config = {
    components: {
        fixture: {
            module: 'aop/Fixture',
            aopConfig: {
                advisors: [
                    {
                        matcher: /method/,
                        advices: {
                            before(...args) {},
                            afterReturning(returnValue) {},
                            afterThrowing(){},
                            after(){},
                            around(joinPoint){}
                        }
                    },
                    {
                        matcher: 'doSomething',
                        advices: {
                            before(...args) {}
                        }
                    },
                    {
                        matcher: (obj, propertyName) => propertyName.lastIndexOf('doSomething1') !== -1,
                        advices: fixtureAdvices
                    }
                ]
            }
        }
    }
};
```