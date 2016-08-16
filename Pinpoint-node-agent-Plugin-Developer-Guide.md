### Pinpoint Node Agent Plugin Developer Guide

About java agent plugins,please refer to [pinpoint java agent dev guide](https://github.com/naver/pinpoint/wiki/Pinpoint-Plugin-Developer-Guide)

### define plugin: confirm the plugin type

cd pinpoint/agent/plugins/[core or user]; mkdir -p ${pluginName}

* touch file: cd ${pluginName}; touch  api.js require.js wrap.js constants.js

    * require.js: define the wrap file for target module,the target module can be node module or self defined module

    * api.js: the target method you want to wrap

    * wrap.js: the wrap method defined in the file

    * constants.js: define constants

* develop (form example: https)

    * require.js: define the wrap file

    ```js
        module.exports = {
        'https': 'wrap.js'
        }
    ```
    * api.js: define the target api info

    ```js
        module.exports = {
            'https.get': '',
            'https.request' : ''
        }
    ```

    * constants.js: define the constants variable 
    
    you should use the variable ServiceTypeConstants and AnnotationConstants.And the serviceType code you should refer to
[pinpoint java agent dev guide](https://github.com/naver/pinpoint/wiki/Pinpoint-Plugin-Developer-Guide)

    ```js
        module.exports.ServiceTypeConstants = {
            serviceType: 9000
        }
        module.exports.AnnotationConstants = {
            args: 0
        }
    ```
    * develop the wrap funtion

        * Plain method
            
            [sample1](https://github.com/peaksnail/pinpoint-node-agent-plugin-sample/tree/master/sample1)

        * Continue trace

            [sample2](https://github.com/peaksnail/pinpoint-node-agent-plugin-sample/tree/master/sample2)

        * Top level method of a node

            * new transaction

                same with plain method

            * Continue transaction 

                [pinpoint continue transaction](https://github.com/naver/pinpoint/wiki/Pinpoint-Plugin-Developer-Guide#222-continue-transaction)

                [sample3](https://github.com/peaksnail/pinpoint-node-agent-plugin-sample/tree/master/sample3)

        *  Methods invoking a remote node
            
            [sample4](https://github.com/peaksnail/pinpoint-node-agent-plugin-sample/tree/master/sample4)

* deploy

    pinpoint is developed by java,so you should convert the node plugin to java plugin(the web will show some undefined value if you don't use the relative java plugin)
    
    cd pinpoint/agent/utils/tools  && node java_code_generator.js ${pluginName}

    it will generate the java plugin directory,and then compile it with maven.Finally you can use the war file deployed in collector and web module.

### test

* test framework [mocha](http://mochajs.org/)

* you can mock_agent.js,require mock_agent.js in your test file

    * global.PinpointNodejsAgent is an instance of pinpoint node agent,and provides method agent.hasReceiveNewData()
      which return true when receive the trace data.

    * plugin test refer to [https plugin test](https://github.com/peaksnail/pinpoint-node-agent/blob/master/test/plugins/core/https/wrap.test.js)
