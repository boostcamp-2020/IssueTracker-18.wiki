Navigation Controller에 Tabbar Controller 추가

 `Navigation Controller`와 `Tabbar Controller` 를 서로 다른 사람이 각자의 `StoryBoard`로 작업하였다. 그 후 git에 `Tabbar Controller`를 작업한 부분이 먼저 `Merge`되고 `Navigation Controller`를 작업한 로컬에서 해당 브랜치를 `Pull`하는 과정에서 충돌이 발생하였다. 이를 해결하기 위하여 StoryBoard의 `Interface Builder`가 아닌 `XML 코드`를 수정하였다.

> 💬`Tmi`: xml 코드가 문법상 혹은 문맥상 오류가 있으면 storyboard를 인터페이스 빌더로 볼 수 조차 없는데 xml 코드 정리해서 storyboard가 보일 때 아주 짜릿하다

<img width="419" alt="46983e724512350c4403a65c1b8d4bc2" src="https://user-images.githubusercontent.com/62557093/97660108-fb266e00-1ab3-11eb-85bf-e22244f1df10.png">
<img width="1161" alt="스크린샷 2020-10-30 오후 1 17 31" src="https://user-images.githubusercontent.com/62557093/97660116-fcf03180-1ab3-11eb-8f4c-8515a760067a.png">
<img width="604" alt="StoryboardAsSourceCode" src="https://user-images.githubusercontent.com/60538517/97659685-f1e8d180-1ab2-11eb-85ff-c30f105e22d6.png">

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a6318d38-061b-467b-a3cc-0bf6ccad0306/_2020-10-30__1.18.09.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a6318d38-061b-467b-a3cc-0bf6ccad0306/_2020-10-30__1.18.09.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42f17e86-9975-4883-92eb-728680fb82fb/_2020-10-30__1.17.31.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42f17e86-9975-4883-92eb-728680fb82fb/_2020-10-30__1.17.31.png)

코드를 제대로 합치고 인터페이스 빌더로 확인했을 때 분명 Tabbar와 Navigation Controller가 둘 다 있음에도 랜덤으로 하나의 컨트롤러만 보이는 문제가 발생하였다.

디버깅 툴을 통해 확인했을 때도 모든 뷰가 다 있는데도 인터페이스 빌더에서만 보이지 않았다. 나중에 알고보니 tabbar와 navigation Controller의 위치가 동일하여 겹쳐져 있어서 안보이는 것이었다...

*인터페이스 빌더 다룰 때에는 씬의 위치도 확인하길...*

<img width="604" alt="StoryboardAsSourceCode" src="https://user-images.githubusercontent.com/60538517/97659677-eb5a5a00-1ab2-11eb-8ac1-8916ec877b5b.gif">


### 최종 결합 시킨 코드

```xml
<?xml version="1.0" encoding="UTF-8"?>
<document type="com.apple.InterfaceBuilder3.CocoaTouch.Storyboard.XIB" version="3.0" toolsVersion="17156" targetRuntime="iOS.CocoaTouch" propertyAccessControl="none" useAutolayout="YES" useTraitCollections="YES" useSafeAreas="YES" colorMatched="YES" initialViewController="uVG-E9-3qU">
    <device id="retina6_1" orientation="portrait" appearance="light"/>
    <dependencies>
        <plugIn identifier="com.apple.InterfaceBuilder.IBCocoaTouchPlugin" version="17125"/>
        <capability name="Safe area layout guides" minToolsVersion="9.0"/>
        <capability name="System colors in document resources" minToolsVersion="11.0"/>
        <capability name="documents saved in the Xcode 8 format" minToolsVersion="8.0"/>
    </dependencies>
    <scenes>
        <!--Issue List View Controller-->
        <scene sceneID="tne-QT-ifu">
            <objects>
                <viewController id="BYZ-38-t0r" customClass="IssueListViewController" customModule="IssueTracker" customModuleProvider="target" sceneMemberID="viewController">
                    <view key="view" contentMode="scaleToFill" id="8bC-Xf-vdC">
                        <rect key="frame" x="0.0" y="0.0" width="414" height="896"/>
                        <autoresizingMask key="autoresizingMask" widthSizable="YES" heightSizable="YES"/>
                        <subviews>
                            <button opaque="NO" contentMode="scaleToFill" contentHorizontalAlignment="center" contentVerticalAlignment="center" lineBreakMode="middleTruncation" translatesAutoresizingMaskIntoConstraints="NO" id="dLA-eF-puQ">
                                <rect key="frame" x="332" y="730" width="64" height="62"/>
                                <constraints>
                                    <constraint firstAttribute="height" constant="62" id="Fu0-Fc-cdJ"/>
                                    <constraint firstAttribute="width" constant="64" id="Sdq-eC-0fW"/>
                                </constraints>
                                <color key="tintColor" red="0.28235294117647058" green="0.52156862745098043" blue="0.76470588235294112" alpha="1" colorSpace="calibratedRGB"/>
                                <state key="normal" image="plus.circle.fill" catalog="system">
                                    <preferredSymbolConfiguration key="preferredSymbolConfiguration" configurationType="pointSize" pointSize="44" scale="large"/>
                                </state>
                            </button>
                            <label opaque="NO" userInteractionEnabled="NO" contentMode="left" horizontalHuggingPriority="251" verticalHuggingPriority="251" text="이슈" textAlignment="natural" lineBreakMode="tailTruncation" baselineAdjustment="alignBaselines" adjustsFontSizeToFit="NO" translatesAutoresizingMaskIntoConstraints="NO" id="0ky-OR-EKQ">
                                <rect key="frame" x="14" y="92" width="59" height="41"/>
                                <fontDescription key="fontDescription" type="boldSystem" pointSize="34"/>
                                <nil key="textColor"/>
                                <nil key="highlightedColor"/>
                            </label>
                        </subviews>
                        <viewLayoutGuide key="safeArea" id="6Tk-OE-BBY"/>
                        <color key="backgroundColor" red="1" green="1" blue="1" alpha="1" colorSpace="calibratedRGB"/>
                        <constraints>
                            <constraint firstItem="6Tk-OE-BBY" firstAttribute="bottom" secondItem="dLA-eF-puQ" secondAttribute="bottom" constant="21" id="41A-ba-3Rn"/>
                            <constraint firstItem="0ky-OR-EKQ" firstAttribute="leading" secondItem="6Tk-OE-BBY" secondAttribute="leading" constant="14" id="5EW-mo-reM"/>
                            <constraint firstItem="0ky-OR-EKQ" firstAttribute="top" secondItem="6Tk-OE-BBY" secondAttribute="top" constant="4" id="PLb-tF-HAG"/>
                            <constraint firstItem="6Tk-OE-BBY" firstAttribute="trailing" secondItem="dLA-eF-puQ" secondAttribute="trailing" constant="18" id="l8L-J0-2ep"/>
                            <constraint firstItem="6Tk-OE-BBY" firstAttribute="trailing" relation="greaterThanOrEqual" secondItem="0ky-OR-EKQ" secondAttribute="trailing" constant="14" id="qkp-is-VgP"/>
                        </constraints>
                    </view>
                    <navigationItem key="navigationItem" id="JhA-gZ-pa9">
                        <barButtonItem key="leftBarButtonItem" title="Filter" id="yo6-TJ-hSO"/>
                        <barButtonItem key="rightBarButtonItem" title="Edit" id="36A-3f-HGV"/>
                    </navigationItem>
                </viewController>
                <placeholder placeholderIdentifier="IBFirstResponder" id="dkx-z0-nzr" sceneMemberID="firstResponder"/>
            </objects>
            <point key="canvasLocation" x="-55" y="100"/>
        </scene>
        <!--Label-->
        <scene sceneID="xQ3-NU-eXu">
            <objects>
                <viewController id="6D2-dG-kf9" sceneMemberID="viewController">
                    <view key="view" contentMode="scaleToFill" id="SDs-eJ-cEu">
                        <rect key="frame" x="0.0" y="0.0" width="414" height="896"/>
                        <autoresizingMask key="autoresizingMask" widthSizable="YES" heightSizable="YES"/>
                        <viewLayoutGuide key="safeArea" id="Vpg-BZ-SWa"/>
                        <color key="backgroundColor" systemColor="systemBackgroundColor"/>
                    </view>
                    <tabBarItem key="tabBarItem" title="Label" image="tag" catalog="system" id="8Lh-LX-0Fu"/>
                </viewController>
                <placeholder placeholderIdentifier="IBFirstResponder" id="V5L-mn-s0E" userLabel="First Responder" customClass="UIResponder" sceneMemberID="firstResponder"/>
            </objects>
            <point key="canvasLocation" x="859" y="100"/>
        </scene>
        <!--Milestone-->
        <scene sceneID="klk-md-dMP">
            <objects>
                <viewController id="xEh-Um-nhX" sceneMemberID="viewController">
                    <view key="view" contentMode="scaleToFill" id="394-Ss-cR4">
                        <rect key="frame" x="0.0" y="0.0" width="414" height="896"/>
                        <autoresizingMask key="autoresizingMask" widthSizable="YES" heightSizable="YES"/>
                        <viewLayoutGuide key="safeArea" id="3S5-bM-CKI"/>
                        <color key="backgroundColor" systemColor="systemBackgroundColor"/>
                    </view>
                    <tabBarItem key="tabBarItem" title="Milestone" image="signpost.right" catalog="system" id="L68-Po-5Ys"/>
                </viewController>
                <placeholder placeholderIdentifier="IBFirstResponder" id="xIt-lf-R1a" userLabel="First Responder" customClass="UIResponder" sceneMemberID="firstResponder"/>
            </objects>
            <point key="canvasLocation" x="1677" y="100"/>
        </scene>
        <!--Tab Bar Controller-->
        <scene sceneID="8AW-fr-5ZU">
            <objects>
                <tabBarController automaticallyAdjustsScrollViewInsets="NO" id="uVG-E9-3qU" sceneMemberID="viewController">
                    <toolbarItems/>
                    <tabBar key="tabBar" contentMode="scaleToFill" insetsLayoutMarginsFromSafeArea="NO" id="Nyc-pJ-a8d">
                        <rect key="frame" x="0.0" y="0.0" width="1000" height="1000"/>
                        <autoresizingMask key="autoresizingMask"/>
                        <color key="backgroundColor" white="0.0" alpha="0.0" colorSpace="custom" customColorSpace="genericGamma22GrayColorSpace"/>
                    </tabBar>
                    <connections>
                        <segue destination="JDi-Ax-9Cx" kind="relationship" relationship="viewControllers" id="fpr-4E-2uK"/>
                        <segue destination="6D2-dG-kf9" kind="relationship" relationship="viewControllers" id="7eo-3W-jT6"/>
                        <segue destination="xEh-Um-nhX" kind="relationship" relationship="viewControllers" id="FKC-3s-rJV"/>
                    </connections>
                </tabBarController>
                <placeholder placeholderIdentifier="IBFirstResponder" id="H5D-9C-cxf" userLabel="First Responder" customClass="UIResponder" sceneMemberID="firstResponder"/>
            </objects>
            <point key="canvasLocation" x="-1761" y="100"/>
        </scene>
        <!--Issue-->
        <scene sceneID="sK1-Ms-BMg">
            <objects>
                <navigationController automaticallyAdjustsScrollViewInsets="NO" id="JDi-Ax-9Cx" sceneMemberID="viewController">
                    <tabBarItem key="tabBarItem" title="Issue" image="info.circle" catalog="system" id="w4M-C0-KE4"/>
                    <toolbarItems/>
                    <navigationBar key="navigationBar" contentMode="scaleToFill" insetsLayoutMarginsFromSafeArea="NO" id="F19-Ug-o2N">
                        <rect key="frame" x="0.0" y="44" width="414" height="44"/>
                        <autoresizingMask key="autoresizingMask"/>
                    </navigationBar>
                    <nil name="viewControllers"/>
                    <connections>
                        <segue destination="BYZ-38-t0r" kind="relationship" relationship="rootViewController" id="yif-o3-Twt"/>
                    </connections>
                </navigationController>
                <placeholder placeholderIdentifier="IBFirstResponder" id="acq-fT-nFs" userLabel="First Responder" customClass="UIResponder" sceneMemberID="firstResponder"/>
            </objects>
            <point key="canvasLocation" x="-952" y="100"/>
        </scene>
    </scenes>
    <resources>
        <image name="info.circle" catalog="system" width="128" height="121"/>
        <image name="plus.circle.fill" catalog="system" width="128" height="121"/>
        <image name="signpost.right" catalog="system" width="128" height="118"/>
        <image name="tag" catalog="system" width="128" height="119"/>
        <systemColor name="systemBackgroundColor">
            <color white="1" alpha="1" colorSpace="custom" customColorSpace="genericGamma22GrayColorSpace"/>
        </systemColor>
    </resources>
</document>
```