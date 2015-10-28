Welcome to the Private-Cocoapods wiki!
When the new version of the pod is complete :

- Update the version number in the podspec in the local folder
- git tag ‘1.2.3’ (in the pod folder)
- git push --tags
- Push all changes to the repository
- pod repo push Private-Cocoapods FFXmasonryAdvancedCollectionViewCompatibility.podspec --verbose  --use-libraries --allow-warnings
- Revert the Podfile in the project back to how it was (without the path)
- pod update in project folder (should get new version)
- check pod has moved back to normal Pods project
- build & test
