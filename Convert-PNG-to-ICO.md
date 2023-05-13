在做托盘图标的过程中，需要一个背景透明的ICO图标，但始终找不到合适的，后来找到一个合适的PNG，但又一直找不到合适的工具把PNG转换成ICO，目前网上流传较多的工具或源码，均只能生成背景不透明的ICO，几经周折，在Cursor的帮助下，总算生成了可用的ICO，现将代码贴出，敬天地。


        using System.Drawing;
        using System.Drawing.Imaging;

        public static void ConvertToIcon(string imagePath, string iconPath, int size)
        {
            using (var img = Image.FromFile(imagePath))
            using (var icon = new Bitmap(size, size))
            using (var g = Graphics.FromImage(icon))
            {
                g.InterpolationMode = System.Drawing.Drawing2D.InterpolationMode.HighQualityBicubic;
                g.DrawImage(img, 0, 0, size, size);
                using (var stream = new MemoryStream())
                {
                    icon.Save(stream, ImageFormat.Png);     // 很重要，PNG才能支持透明色
                    var iconBytes = stream.ToArray();
                    using (var iconFile = new FileStream(iconPath, FileMode.Create))
                    using (var iconWriter = new BinaryWriter(iconFile))
                    {
                        //  =========== ICO 文件头 Start ==============
                        iconWriter.Write((short)0); // 0 - reserved, must be 0
                        iconWriter.Write((short)1); // 1 - ICO file type
                        iconWriter.Write((short)1); // 1 - number of icon images
                        iconWriter.Write((byte)icon.Width); // image width
                        iconWriter.Write((byte)icon.Height); // image height
                        iconWriter.Write((byte)0); // number of colors in the color palette
                        iconWriter.Write((byte)0); // reserved, must be 0
                        iconWriter.Write((short)0); // color planes
                        iconWriter.Write((short)32); // bits per pixel
                        iconWriter.Write(iconBytes.Length); // size of the image data
                        iconWriter.Write((int)(6 + 16)); // offset of image data
                        //  =========== ICO 文件头 End ==============
                        iconWriter.Write(iconBytes); // image data
                    }
                }
            }
        }