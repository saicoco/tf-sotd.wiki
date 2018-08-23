```python

def rectify_that_part_of_photo(img_copy, qboxs, target_path=None, prefix=None):

   # 打开一份备份img

    for i, qbox in enumerate(qboxs):
        roi_mask = np.zeros(img_copy.shape[:2], dtype=np.uint8)
        item = qbox.strip('\n').split(',')
        try:
            qbox = map(eval, item[:8])
            txt = item[-1].replace("&nbsp;", "")
            label_name = os.path.join(target_path, prefix+'{}.txt'.format(i))

            pts = np.array(qbox).reshape(4, 2)
            cv2.fillPoly(roi_mask, pts.astype(np.int32)[np.newaxis, :, :], 1)
            # cv2.imwrite('roi_mask.jpg', roi_mask*255)
            img_roi = cv2.bitwise_and(img_copy, img_copy, mask=roi_mask)
            # cv2.imwrite('img_roi_mask.jpg', img_roi)
            rbox = cv2.minAreaRect(pts)
            (x, y), (w, h), angle = rbox
            center = (w//2, h//2)
            # if w/float(h) < 1:
            #     continue
            if angle < -45:
                angle = -(90 + angle)
            else:
                angle = -angle
            M = cv2.getRotationMatrix2D(center=center, angle=angle, scale=1.0)
            img = cv2.warpAffine(img_roi, M, img_roi.shape[:2][::-1], borderMode=cv2.BORDER_REPLICATE)
            # cv2.imwrite('rotetad_img.jpg', img)

            idxes = np.where(img[:,:,0] !=0)
            x0 = np.min(idxes[0])
            x1 = np.max(idxes[0])
            y0 = np.min(idxes[1])
            y1 = np.max(idxes[1])
            w, h = x1 - x0, y1 - y0
            tmp_img = img[x0:x1+1, y0:y1+1, :]
            # tmp_img[np.where(tmp_img==0)] = np.max(tmp_img)

            img_name = os.path.join(target_path, prefix + '{}.jpg'.format(i))
            cv2.imwrite(img_name, tmp_img)
            with io.open(label_name, 'w', encoding='utf-8') as f:
                f.writelines(txt)
            print("save img and label file: {}, {}".format(label_name, img_name))
        except:
            continue

```

### 大致思路
- 首先通过poly绘制mask
- 通过`cv2.bitwise_and`获取mask
- 然后获取文字区域
- 进行旋转
- 获取文字区域