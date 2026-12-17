import cv2
import mediapipe as mp
import time
mpDraw = mp.solutions.drawing_utils
mpPose = mp.solutions.pose
pose = mpPose.Pose()
cap =cv2.VideoCapture('d:/picture/sail.mp4')
pT = 0
import cv2

cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)

if cap.isOpened():
    print("攝影機開啟成功！")
else:
    print("攝影機開啟失敗！")

success, img = cap.read()

print("影像讀取狀態：", success)

cap.release()
cap.read
import cv2
import mediapipe as mp

cap = cv2.VideoCapture(0, cv2.CAP_DSHOW)

mp_pose = mp.solutions.pose
mp_draw = mp.solutions.drawing_utils

pose = mp_pose.Pose()

while True:
    success, img = cap.read()

    if not success:
        print("攝影機讀取失敗")
        break

    imgRGB = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

    results = pose.process(imgRGB)

    if results.pose_landmarks:
        mp_draw.draw_landmarks(
            img,
            results.pose_landmarks,
            mp_pose.POSE_CONNECTIONS
        )

    cv2.imshow("Pose Detection", img)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
pose.close()
cv2.destroyAllWindows()
cap.read
while True:
    success, img = cap.read()
    imgRGB=cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    results = pose.process(imgRGB)
    # print(results.pose_landmarks)
    if results.pose_landmarks:
        mpDraw.draw_landmarks(img,results.pose_landmarks,mpPose.POSE_CONNECTIONS )
        for id,lm in enumerate(results.pose_landmarks.landmark):
            h,w,c=img.shape
            cx, cy =int(lm.xw),int(lm.yh)
            cv2.circle(img,(cx,cy),5,(255,0,0),cv2.FILLED)
            #print(id, cx, cy)
    cT =time.time()
    fps = 1/(cT-pT)
    pT = cT
    cv2.putText(img, str(int(fps)),(10,70),cv2.FONT_HERSHEY_PLAIN,3,(255,0,255),3)
    cv2.imshow("Image",img)
    cv2.waitKey(1)
cap.read
cv2.destroyAllWindows()
cap.release()
