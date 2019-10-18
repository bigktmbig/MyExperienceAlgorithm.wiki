=================================================Redux saga
* actions : định nghĩa các action: states to props và dispatch to props (variables or functions)
* containers: định nghĩa các function: mapStateToProps(state), mapDispatchToProps(dispatch), connect()
* reducers: change state follow action
* stores: create store, rootSaga, rootReducer
===================================================build with Xcode
* delete /ios folder and rebuld by cmd: `react-native upgrade --legacy true`
* `cd ios` and `pod install`
* `react-native link`
* `react-native run-ios`