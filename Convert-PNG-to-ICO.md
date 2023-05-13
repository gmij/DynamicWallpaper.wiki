在做托盘图标的过程中，需要一个背景透明的ICO图标，但始终找不到合适的，后来找到一个合适的PNG，但又一直找不到合适的工具把PNG转换成ICO，目前网上流传较多的工具或源码，均只能生成背景不透明的ICO，几经周折，在GPT的帮助下，总算生成了可用的ICO，现将代码贴出，敬天地。



        public static void ConvertToIcon(string imagePath, string iconPath, int size)
        {
            using (var img = Image.FromFile(imagePath))
            {
                using (var icon = new Bitmap(img.Width, img.Height))
                {
                    using (var g = Graphics.FromImage(icon))
                    {
                        g.InterpolationMode = System.Drawing.Drawing2D.InterpolationMode.HighQualityBicubic;
                        g.DrawImage(img, 0, 0, img.Width, img.Height);
                    }
                    using (var stream = new System.IO.MemoryStream())
                    {
                        icon.Save(stream, ImageFormat.Png);      // 这儿是很关键的一个， 要设置成PNG，不然背景会不透明。
                        var iconBytes = stream.ToArray();
                        using (var iconFile = new System.IO.FileStream(iconPath, System.IO.FileMode.Create))
                        {
                            var iconWriter = new System.IO.BinaryWriter(iconFile);
                            //================== 写ICO的文件头，很重要 start ==================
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
                            //================== 写ICO的文件头，很重要 end ==================
                            iconWriter.Write(iconBytes); // image data
                            iconWriter.Flush();
                        }
                    }
                }
            }
        }